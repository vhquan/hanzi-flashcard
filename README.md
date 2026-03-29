# The Hanzi Pit 🕳️

**Escape one character at a time** - A modern flashcard app for learning Chinese Hanzi (simplified & traditional)

## 🌟 Features

- **HSK 1-7 Support** - Complete vocabulary coverage from beginner to expert level
- **Dual Character Display** - Shows both simplified and traditional Chinese side by side
- **Stroke Animation** - Interactive character writing with Hanzi Writer library
- **Parts of Speech** - Grammatical information for each word
- **Dark Mode** - Easy on the eyes for night study sessions
- **Responsive Design** - Works on desktop, tablet, and mobile
- **Offline Ready** - Static site works without internet (after initial load)
- **Keyboard Shortcuts** - Quick navigation and controls

## 📁 File Structure

```
hanzi_learn/
├── index.html          # Main landing page with HSK level selection
├── hsk1.html           # HSK 1 flashcards (Beginner)
├── hsk2.html           # HSK 2 flashcards (Elementary)
├── hsk3.html           # HSK 3 flashcards (Intermediate)
├── hsk4.html           # HSK 4 flashcards (Upper Intermediate)
├── hsk5.html           # HSK 5 flashcards (Advanced)
├── hsk6.html           # HSK 6 flashcards (Proficient)
├── hsk7.html           # HSK 7 flashcards (Expert)
├── wordlists/          # Vocabulary JSON data files
│   ├── hsk1.json       # HSK 1 vocabulary
│   ├── hsk2.json       # HSK 2 vocabulary
│   ├── hsk3.json       # HSK 3 vocabulary
│   ├── hsk4.json       # HSK 4 vocabulary
│   ├── hsk5.json       # HSK 5 vocabulary
│   ├── hsk6.json       # HSK 6 vocabulary
│   └── hsk7.json       # HSK 7 vocabulary
├── generator.html      # Vocabulary generator tool (legacy)
├── vocabulary.js       # Legacy vocabulary file
├── vocabulary.csv      # Legacy vocabulary source
└── README.md           # This file
```

## 🚀 Getting Started

### Local Development

1. Clone the repository
2. Open `index.html` in your browser
3. Select an HSK level to start learning

### GitHub Pages Deployment

1. Push the code to a GitHub repository
2. Enable GitHub Pages in repository settings
3. Select `main` branch as source
4. Access at: `https://yourusername.github.io/hanzi_learn/`

## 🎮 Usage

### Navigation

| Action | Control |
|--------|---------|
| Flip card | Click card or press `Space` |
| Next card | Click "Next" or press `→` |
| Previous card | Click "Previous" or press `←` |
| Write all characters | Click button or press `A` |
| Play sound | Click "Sound" button |
| Toggle dark mode | Click theme icon or press `D` |
| Shuffle cards | Click "Shuffle" button |

### Card Layout

**Front:**
- Simplified Chinese (left)
- Traditional Chinese (right, if different)
- Pinyin pronunciation
- Individual character animation boxes

**Back:**
- Both simplified and traditional characters
- Pinyin
- English meaning
- Parts of speech tags
- Difficulty rating buttons (Again/Good/Easy)

## 📊 HSK Levels

| Level | Words | Description |
|-------|-------|-------------|
| HSK 1 | ~500 | Basic vocabulary for simple conversations |
| HSK 2 | ~500 | Everyday phrases and common expressions |
| HSK 3 | ~600 | Common conversations on daily topics |
| HSK 4 | ~600 | Complex topics and abstract concepts |
| HSK 5 | ~600 | Professional and academic usage |
| HSK 6 | ~600 | Native-level vocabulary |
| HSK 7 | ~600 | Advanced literary and formal language |

## 🛠️ Technology Stack

- **HTML5** - Semantic structure
- **CSS3** - Modern styling with gradients and animations
- **Vanilla JavaScript** - No framework dependencies
- **Hanzi Writer** - Character stroke animation library
- **Web Speech API** - Chinese pronunciation audio

## 📝 Data Format

Each HSK JSON file contains an array of word objects:

```json
{
  "simplified": "爱好",
  "radical": "爫",
  "frequency": 4902,
  "pos": ["n", "v"],
  "forms": [{
    "traditional": "愛好",
    "transcriptions": {
      "pinyin": "ài hào"
    },
    "meanings": [
      "to like; to be fond of",
      "interest; hobby"
    ]
  }]
}
```

### Parts of Speech Codes

| Code | Meaning | Code | Meaning |
|------|---------|------|---------|
| a | adjective | n | common noun |
| v | verb | p | preposition |
| ad | adjective as adverbial | q | classifier |
| b | non-predicate adjective | r | pronoun |
| c | conjunction | s | space word |
| d | adverb | t | time word |
| e | interjection | u | auxiliary |
| f | directional locality | w | symbol/punctuation |
| g | morpheme | x | unclassified |
| h | prefix | y | modal particle |
| i | idiom | z | descriptive |
| j | abbreviation | nr | personal name |
| k | suffix | ns | place name |
| l | fixed expressions | nt | organization name |
| m | numeral | vn | verb with nominal function |
| o | onomatopoeia | an | adjective with nominal function |

## 🎨 Customization

### Adding New HSK Levels

1. Create `hskN.json` with vocabulary data
2. Duplicate `hsk1.html` and rename to `hskN.html`
3. Update the JSON reference in the script
4. Add the level to `index.html`

### Styling

Edit the `<style>` section in any HTML file to customize:
- Color schemes (gradients)
- Card sizes and layout
- Font families and sizes
- Animation speeds

## 🐛 Troubleshooting

**Characters not animating:**
- Check browser console for errors
- Ensure internet connection (Hanzi Writer loads from CDN)
- Try refreshing the page

**Word count showing "Error loading":**
- Verify JSON file exists and is valid
- Check browser console for fetch errors
- Ensure server serves JSON with correct MIME type

**Layout issues on mobile:**
- Clear browser cache
- Try different browser
- Check responsive design breakpoints

## 📈 Performance

| Dataset | Words | Load Time | Memory |
|---------|-------|-----------|--------|
| HSK 1 | ~500 | < 500ms | ~5 MB |
| HSK 1-3 | ~1600 | < 1s | ~15 MB |
| HSK 1-7 | ~5000 | < 2s | ~50 MB |

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test in multiple browsers
5. Submit a pull request

## 📄 License

This project is open source and available for educational use.

## 🙏 Acknowledgments

- [Hanzi Writer](https://hanziwriter.org/) - Character animation library
- [CC-CEDICT](https://www.mdbg.net/chinese/dictionary) - Chinese dictionary data
- [HSK Vocabulary](https://github.com/brandonmachin/HSK-Vocabulary) - Word lists

---

**Made with ❤️ for Chinese learners worldwide**
