# AnimFX.js - NPM Deployment Guide

## 🚀 How to Deploy Your Library to NPM

### Prerequisites

1. **Create NPM Account**: Sign up at [npmjs.com](https://www.npmjs.com/)
2. **Install NPM CLI**: Comes with Node.js installation
3. **Login to NPM**: Run `npm login` in terminal

### Step-by-Step Deployment Process

#### 1. Prepare Your Package

```bash
# Ensure all dependencies are installed
npm install

# Build the library
npm run build

# Run tests
npm test
```

#### 2. Update Package Information

Edit `package.json` to customize:
- `name`: Your unique package name (check availability on npmjs.com)
- `author`: Your name/organization
- `repository`: Your GitHub repository URL
- `homepage`: Your project homepage
- `description`: Package description

#### 3. Login to NPM

```bash
npm login
```

Enter your NPM credentials when prompted.

#### 4. Publish to NPM

```bash
# For first-time publishing
npm publish

# For updates (increment version first)
npm version patch  # or minor/major
npm publish
```

### 🔧 Package Configuration

Your `package.json` is already configured with:

- **Main Entry**: `dist/animfx.min.js` (built version)
- **Module Entry**: `src/index.js` (ES6 modules)
- **Files**: Only necessary files are included in the package
- **Scripts**: Build, test, and development scripts
- **Keywords**: SEO-optimized for discoverability

### 📦 What Gets Published

The following files/folders will be included in your NPM package:
- `dist/` - Built library files
- `src/` - Source code
- `README.md` - Documentation
- `LICENSE` - License file
- `package.json` - Package configuration

### 🎯 Usage After Publishing

Once published, users can install your library:

```bash
npm install animfx-js
```

And use it in their projects:

```html
<!-- CDN -->
<script src="https://unpkg.com/animfx-js@latest/dist/animfx.min.js"></script>

<!-- Or via npm -->
<script>
import AnimFX from 'animfx-js';
const fx = new AnimFX();
</script>
```

### 📈 Version Management

Use semantic versioning:
- **Patch** (1.0.1): Bug fixes
- **Minor** (1.1.0): New features (backward compatible)
- **Major** (2.0.0): Breaking changes

```bash
npm version patch   # 1.0.0 → 1.0.1
npm version minor   # 1.0.0 → 1.1.0
npm version major   # 1.0.0 → 2.0.0
```

### 🔍 Verify Publication

After publishing, verify your package:
1. Visit `https://www.npmjs.com/package/your-package-name`
2. Test installation: `npm install your-package-name`
3. Check CDN: `https://unpkg.com/your-package-name@latest/`

### 🛠️ Maintenance

Keep your package updated:
1. Fix bugs and add features
2. Update version number
3. Rebuild: `npm run build`
4. Republish: `npm publish`

### 📊 Package Stats

Monitor your package performance:
- NPM downloads: npmjs.com package page
- GitHub stars: If you have a repository
- User feedback: Issues and pull requests

---

**Ready to publish?** Follow the steps above and your AnimFX library will be available to developers worldwide! 🌍
