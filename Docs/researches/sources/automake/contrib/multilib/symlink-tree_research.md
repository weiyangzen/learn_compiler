# Research: sources/automake/contrib/multilib/symlink-tree

## Purpose
This helper shell script creates a recursive symlink tree from a source directory, skipping specified names and a small built-in ignore list.

## Important APIs/data structures
- Command-line API: `symlink-tree srcdir "ignore1 ignore2 ..."`
- State is carried in `prog`, `srcdir`, `ignore`, `ignore_additional`, and `newsrcdir`.
- There are no shell functions; the file is a straight recursive traversal.

## Control flow
The script validates its argument count, normalizes `prog` and `newsrcdir` so recursive calls work from child directories, lists every entry in `srcdir`, and branches by entry type. Directories not in the ignore lists are created locally and recursed into; files are recreated as symlinks targeting the source tree.

## Dependencies
- Requires standard shell utilities: `ls`, `mkdir`, `rm`, `ln`, and subshell `cd`.
- Intended for GCC-style multilib build setups.

## Integration points
`config-ml.in` and the multilib example tests use this script to build mirrored source trees across multilib configurations. The script's relative-path handling is specifically tuned for recursive descent.

## Risks
- `for f in \`ls -a\`` is whitespace-fragile and will mis-handle names containing newlines or unusual characters.
- Existing files are removed unconditionally before symlinking.
- Recursive symlink-tree generation assumes the ignore list is sufficient to avoid loops or metadata directories that should not be mirrored.

## Test/build signals
- The observable signal is a destination tree whose directories exist and whose non-ignored files are symlinks back into `srcdir`.
- The script emits simple progress messages like `..working in` and `..linked`, which serve as runtime tracing.
