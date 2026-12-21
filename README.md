# Weilliptic Marketplace for Claude Code

The Claude Code plugin marketplace for **Weilliptic Receipts**: AI code provenance on [WeilChain](https://console.weilliptic.ai/dashboard). Every AI-assisted file edit, prompt and commit is recorded as a tamper-proof receipt, viewable in [Codensics](https://codensics.weilliptic.ai).

This repository is only the catalog (`.claude-plugin/marketplace.json`). Each plugin lives in its own repository, and the catalog points at one release tag of it:

| Plugin | For | Plugin repository |
|---|---|---|
| `weilliptic-receipts` | macOS (Apple silicon) | [`claude-code-hooks`](https://github.com/weilliptic-public/claude-code-hooks) |
| `weilliptic-receipts-windows` | Windows 10 and 11 (x64) | [`claude-code-hooks-windows`](https://github.com/weilliptic-public/claude-code-hooks-windows) |

Install the one for your operating system; the other one won't run on your machine.

## Install

```
claude plugin marketplace add weilliptic-public/claude-plugins-marketplace
```

then, on macOS:

```
claude plugin install weilliptic-receipts@weilliptic-marketplace
```

or on Windows:

```
claude plugin install weilliptic-receipts-windows@weilliptic-marketplace
```

Or in Claude Code: `/plugin`, the `weilliptic-marketplace` marketplace, then the plugin for your system. Restart Claude Code; the first session in a repository installs the git hooks. Add `.weilliptic/` to the project's `.gitignore`.

**Wallet:** export it from the Weilliptic browser extension; the plugins find `wallet.wc` in your Downloads folder. To keep it elsewhere, set `WEILLIPTIC_ACCOUNT_FILE` to its path.

**Windows:** Claude Code runs the hooks in Git Bash, so [Git for Windows](https://git-scm.com/download/win) is required.

## Update

```
claude plugin marketplace update weilliptic-marketplace
claude plugin update weilliptic-receipts@weilliptic-marketplace
```

(`weilliptic-receipts-windows@weilliptic-marketplace` on Windows.) A new version reaches you when this catalog moves the plugin's entry to a new release tag.

## Remove

```
claude plugin uninstall weilliptic-receipts@weilliptic-marketplace
```

## Moving from the earlier Windows marketplace

Windows plugin 0.1.0 came from a marketplace inside `claude-code-hooks-windows` (`weilliptic-windows`). Move once:

```
claude plugin uninstall weilliptic-receipts@weilliptic-windows
claude plugin marketplace remove weilliptic-windows
```

then install as above.

## License

The plugins: MIT (see each plugin repository).
