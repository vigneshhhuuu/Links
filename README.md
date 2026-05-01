<div align="center">

# 🔗 Link Redirect

### Personal URL shortener & redirect service

A minimal, elegant GitHub Pages project for managing all your important links in one place.

[Demo](https://yourusername.github.io) • [Getting Started](#-setup) • [Features](#-features)

![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Deployed-brightgreen)
![License](https://img.shields.io/badge/License-MIT-blue)
![Maintenance](https://img.shields.io/badge/Maintained-Yes-success)

</div>

---

## ✨ Features

- ⚡ **Instant redirects** - Lightning-fast redirects with no delays
- 🎯 **Centralized config** - All links managed in one `config.json` file
- 🔧 **Zero maintenance** - Add new links without creating new HTML files
- 🎨 **Beautiful UI** - Modern, animated design with glass-morphism effects
- 🌐 **Clean URLs** - Professional short links like `yourdomain.com/linkedin`
- 🛡️ **Fallback handling** - Elegant 404 page for invalid routes
- 📱 **Responsive** - Works perfectly on all devices
- 🚀 **GitHub Pages ready** - Deploy in minutes

## 📁 Project Structure

```
.
├── index.html      # Main redirect handler
├── config.json     # Centralized route configuration
└── README.md       # This file
```

## 🔧 Setup

### 1. Update Configuration

Edit `config.json` to add your personal links:

```json
{
  "routes": {
    "/linkedin": "https://www.linkedin.com/in/yourusername",
    "/github": "https://github.com/yourusername",
    "/x": "https://x.com/yourusername",
    "/mail": "mailto:your.email@example.com",
    "/project1": "https://github.com/yourusername/project1",
    "/project2": "https://github.com/yourusername/project2"
  },
  "fallbackUrl": "/"
}
```

### 2. Deploy to GitHub Pages

1. Create a new GitHub repository (e.g., `links` or use your username repository `yourusername.github.io`)
2. Push these files to the repository
3. Go to repository Settings → Pages
4. Set Source to "Deploy from a branch"
5. Select branch `main` and folder `/ (root)`
6. Save and wait for deployment

### 3. Use Your Links

Access your links at:
- `https://yourusername.github.io/linkedin`
- `https://yourusername.github.io/github`
- `https://yourusername.github.io/project1`

Or if using a custom domain:
- `https://yourdomain.com/linkedin`
- `https://yourdomain.com/github`

## ➕ Adding New Links

Simply edit `config.json` and add a new route:

```json
{
  "routes": {
    "/linkedin": "https://www.linkedin.com/in/yourusername",
    "/dribbble": "https://dribbble.com/yourusername"
  }
}
```

Commit and push - that's it! No need to create new HTML files.

## 🎨 Customization

### Change the Loading/Error Page Style

Edit the `<style>` section in `index.html` to customize colors, fonts, and layout.

### Add Analytics

Add your analytics script before the closing `</head>` tag in `index.html`:

```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_MEASUREMENT_ID');
</script>
```

## 🔒 Custom Domain (Optional)

1. Create a file named `CNAME` with your domain:
   ```
   links.yourdomain.com
   ```

2. Configure DNS with your domain provider:
   - Add a CNAME record pointing to `yourusername.github.io`
🎨 Design

The system features a modern, minimal design with:
- Animated gradient backgrounds
- Glass-morphism effects with backdrop blur
- Smooth animations and transitions
- Dark theme optimized for readability
- Mobile-first responsive design

## 📝 Technical Details

- Redirects are instant using `window.location.replace()`
- Routes are case-sensitive by default
- Both `/route` and `/route/` work (trailing slash handled)
- The homepage (/) shows an elegant welcome page
- Pure static files - no build process required
- Works with any modern browser
- Routes are case-sensitive by default
- B🌟 Showcase

Using this project? [Open an issue](https://github.com/yourusername/links/issues) to have your site featured here!

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the [issues page](https://github.com/yourusername/links/issues).

## 📄 License

MIT License - Free to use and modify for personal or commercial projects.

---

<div align="center">

**[⬆ Back to Top](#-link-redirect)**

Made with ❤️ by [Your Name](https://github.com/yourusername)

If you found this helpful, consider giving it a ⭐!

</div>
## 🐛 Troubleshooting

**Links not working after deployment?**
- Ensure GitHub Pages is enabled in repository settings
- Check that `config.json` is in the root directory
- Verify the JSON syntax is valid

**404 errors?**
- GitHub Pages may take a few minutes to deploy
- Check the repository name matches your GitHub username (for user pages)

## 📄 License

Free to use and modify for personal or commercial projects.
