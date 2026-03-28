# Software Engineering Basics Cheat Sheet

A practical starter repo for learning the basics of software engineering without diving deep into coding first.

This repo is designed to teach real-world fundamentals:
- using the terminal
- navigating files and folders
- installing tools
- understanding Git and GitHub
- working with branches and pull requests
- building confidence in a developer setup

## How to use this repo

Read this cheat sheet first, then work through the exercises in order.

### Study flow
1. Read this `README.md`
2. Open the `exercises/` folder
3. Complete one exercise at a time
4. Create a branch for your work
5. Make a small change
6. Commit and push it
7. Open a pull request

---

## 1. Terminal / Command Line Essentials
Think of the terminal as your control center.

### Navigation
```bash
pwd              # show current folder
ls               # list files and folders
cd folder_name   # move into a folder
cd ..            # go up one level
cd ~             # go to home folder
```

### File Operations
```bash
touch file.txt        # create a file
mkdir folder_name     # create a folder
rm file.txt           # remove a file
rm -rf folder_name    # remove a folder and contents (be careful)
cp file1 file2        # copy a file
mv file1 file2        # move or rename a file
```

### Helpful Shortcuts
```bash
clear           # clear the terminal
history         # show past commands
!!              # run the previous command again
```

---

## 2. Git and GitHub Basics
Git tracks changes. GitHub stores and shares repos online.

### One-time setup
```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

### Basic workflow
```bash
git clone <repo_url>     # download a repo
git status               # see what changed
git add .                # stage changes
git commit -m "message"  # save changes
git push                 # upload changes
git pull                 # download latest changes
```

### Branching
```bash
git branch
git checkout -b practice-1
git checkout main
git merge practice-1
```

### Good habit
Do not work directly on `main` unless you truly mean to.
Use a branch for practice.

---

## 3. Installing and Managing Tools
A package manager helps install software from the command line.

### Common package managers
- macOS: `brew` (Homebrew)
- Ubuntu/Debian Linux: `apt`
- Windows: `winget` or `choco`

### Examples
```bash
brew install git
brew install node
```

### Check versions
```bash
git --version
node -v
python3 --version
```

---

## 4. Running Projects
Most repos include instructions in a `README.md`.

### JavaScript / Node
```bash
npm install
npm start
npm run build
```

### Python
```bash
pip install -r requirements.txt
python app.py
```

The point is not to memorize every command. The point is to recognize patterns.

---

## 5. Environment Variables
Environment variables store config like API keys, ports, or database URLs.

```bash
export API_KEY=12345
echo $API_KEY
```

Example `.env` file:
```env
API_KEY=12345
```

Never commit real secrets to GitHub.

---

## 6. Debugging Basics
When something breaks:
1. Read the error message carefully
2. Check whether you are in the right folder
3. Check whether dependencies were installed
4. Check whether you pulled the latest code
5. Search the exact error message

A lot of software engineering is staying calm and troubleshooting one step at a time.

---

## 7. Mental Models
These are more important than memorizing commands.

- Everything is a file, folder, process, or network request
- You are always somewhere in the file system
- Git is a history of changes
- GitHub is where repos are shared and reviewed
- Most problems are easier when broken into smaller steps

---

## 8. Pro Tips
- Use `Tab` to autocomplete commands
- Use the up arrow to reuse previous commands
- Read the repo's `README.md` before guessing
- Ask: what changed since the last time this worked?
- Be careful with `rm -rf`

---

## 9. First Practice Mission
After cloning this repo:
1. Create a branch called `practice-1`
2. Open one file in `exercises/`
3. Add one note in your own words
4. Commit the change
5. Push the branch to GitHub
6. Open a pull request

---

## Repo structure
```text
.
├── README.md
└── exercises
    ├── 01-terminal.md
    ├── 02-git-github.md
    └── 03-dev-setup.md
```

## Suggested first commands
```bash
git clone <repo_url>
cd dev-basics-cheatsheet
git checkout -b practice-1
open README.md
```

## Goal
The goal is not to become an expert overnight.
The goal is to become comfortable enough to explore, break things safely, and recover.
