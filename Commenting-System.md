# Commentarium Wiki - Commenting System

## 📝 Adding Comments
Commentarium allows users to add comments to any webpage without modifying its original content. Comments are linked to URLs and displayed dynamically through the Commentarium interface.

### ✨ Features
- **Persistent Comments**: Comments are stored and retrieved based on the parsed URL.
- **User Authentication**: Only authenticated users (Google or anonymous) can post comments.

## 🔍 URL Parsing Logic
To ensure consistency in linking comments to URLs, Commentarium implements a parsing system that:
1. **Removes Unnecessary Query Parameters**: Most tracking parameters (e.g., `utm_source`, `ref`) are stripped to avoid duplicate comment threads.
2. **Keeps Essential Parameters**: Only important parameters like `q`, `v`, `id`, and `search` are retained.
3. **Handles Sensitive Paths**: Paths containing API keys, authentication tokens, or excessively long segments trigger a warning but are not removed.
4. **Normalizes URLs**:
   - Removes trailing slashes.
   - Encodes and decodes special characters correctly.
   - Strips "www." prefix from domains.

### 🔗 Example Transformations
| Original URL | Parsed URL |
|------------------------------|--------------------------------|
| `https://example.com/page?q=hello&v=123&utm_source=google` | `example.com/page?q=hello&v=123` |
| `https://www.example.com/search?id=456&ref=twitter` | `example.com/search?id=456` |
| `https://example.com/private/token=abcd1234` | (Warning issued for sensitive info) |

## 📌 Why This Matters
- **Prevents Duplicate Comment Threads**: By stripping unnecessary parameters, comments remain linked to the correct page.
- **Protects User Privacy**: Ensures sensitive data is not unintentionally exposed in comment threads.
- **Enhances Consistency**: Standardizes URL formats to avoid confusion.

For further improvements or bug reports, check out [GitHub Issues](https://github.com/your-repo/commentarium/issues).
