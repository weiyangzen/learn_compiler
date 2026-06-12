# Research: sources/coccinelle/editors/emacs/cocci-ediff.el

## Purpose
An Emacs integration layer that combines `cocci-mode`, `dired`, and `ediff` so users can run `spatch`, inspect generated outputs, and merge semantic-patch results interactively. It is the most feature-rich editor-side file in this subset.

## Important APIs/Data Structures
- The core entry points are `cocci-directory`, `cocci-ediff-merge`, `cocci-ediff-diff`, `cocci-dired-run-spatch`, `cocci-dired-compile-spatch`, and `cocci-dired-compile-makeok`, with `cocci-corresponding-file` and status helpers tying results back to source files.
- The Lisp surface is built from `get-spatch-output-buffer`, `cocci-spatch-cmd`, `cocci-makeok-cmd`, `cocci-convert-ends`, `cocci-merge-files`, `cocci-ediff-setup-windows-plain`, `cocci-diff-files`, `cocci-dired-compile-makeok`, `cocci-dired-compile-spatch`, `cocci-apply-spatch`, `cocci-ediff-merge`, `cocci-ediff-diff`, `cocci-dired-view-file`, `cocci-dired-view-corresponding-file`, `cocci-dired-run-spatch`, `cocci-dired-run-makeok`, `cocci-run-makeok`, `cocci-dired-mark-c-files`.

## Control Flow
The file sets configurable paths and arguments, defines a `cocci-dired-mode` keymap, constructs shell commands for `spatch` and `make ok`, launches diff/merge sessions, tracks transient editor state such as current cocci buffer and output buffer, and provides directory views with status-aware marking and refresh commands.

## Dependencies
- It requires Emacs packages `dired`, `dired-x`, `ediff`, and `cocci-mode`, and it shells out to `spatch` and `make` using user-configured filesystem paths.

## Integration Points
The file integrates with user-facing editor support, connecting semantic-patch assets to Emacs or Vim workflows rather than to the core matching engine.

## Risks
Editor behavior depends on Emacs versions, local configuration, and external `spatch` paths, so UI commands can fail even when the underlying semantic patch is valid.

## Test/Build Signals
No automated test harness is declared in this subset; the practical signal is whether Emacs can load the file, activate the mode, and execute the interactive commands without Lisp errors.
