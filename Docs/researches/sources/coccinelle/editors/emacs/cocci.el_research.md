# Research: sources/coccinelle/editors/emacs/cocci.el

## Purpose
The primary Emacs major mode for editing semantic patches and isomorphism files. It defines syntax highlighting, faces, key bindings, menu items, and convenience commands for switching between `.cocci` and `.c` files.

## Important APIs/Data Structures
- The public user-facing entry point is `cocci-mode`; supporting helpers include `cocci-replace-modifiers`, `switch-between-cocci-c`, and the `cocci-font-lock-keywords`/`cocci-mode-map` state that drives buffer behavior.
- The Lisp surface is built from `join-sep`, `cocci-replace-modifiers`, `switch-between-cocci-c`, `cocci-mode`, `cocci-menu`, `cocci-mode-abbrev-table`, `cocci-mode-map`, `cocci-mode-syntax-table`, `cocci-mode-hook`, `cocci-number-face`, `cocci-punctuation-face`, `cocci-problem-face`, `cocci-special-face`, `cocci-rulename-face`, `cocci-minus-face`, `cocci-plus-face`, `cocci-match-face`, `cocci-script-face`.

## Control Flow
Load-time code defines faces, keyword tables, the font-lock matcher list, syntax tables, and key maps. Interactive commands such as `cocci-mode`, `cocci-replace-modifiers`, and `switch-between-cocci-c` then attach that behavior to user buffers.

## Dependencies
- The mode depends on standard Emacs font-lock, easy-menu, syntax-table support, and optional `cc-mode` integration for cross-file navigation.
- Runtime editor dependencies explicitly required are `cocci-mode`.

## Integration Points
The file integrates with user-facing editor support, connecting semantic-patch assets to Emacs or Vim workflows rather than to the core matching engine.

## Risks
Editor behavior depends on Emacs versions, local configuration, and external `spatch` paths, so UI commands can fail even when the underlying semantic patch is valid.

## Test/Build Signals
No automated test harness is declared in this subset; the practical signal is whether Emacs can load the file, activate the mode, and execute the interactive commands without Lisp errors.
