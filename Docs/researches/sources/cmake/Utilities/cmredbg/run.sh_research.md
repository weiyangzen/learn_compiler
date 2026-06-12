# Research: sources/cmake/Utilities/cmredbg/run.sh

## Purpose
This shell script launches the regex-debugging workflow around `match.cmake`. It splits the current `tmux` session, continuously reruns the CMake matcher in one pane, and opens the regex/content files in the user's editor.

## Important APIs/Data Structures
- `die()`: local error helper that prints to stderr and exits nonzero.
- Environment usage: `TMUX` must be set and `EDITOR` selects the editor, defaulting to `nano`.
- `tmux split-window` and `tmux select-pane` for the live layout.
- `watch --interval 1 cmake -P match.cmake` for continuous evaluation.

## Control Flow
The script enables `set -e`, validates that `tmux` and `watch` exist, and requires execution from inside an active `tmux` session. It resolves the editor from `$EDITOR` or `nano`, verifies that executable too, then creates a bottom pane running the watcher loop in the current directory. Finally it launches the editor on `re.txt` and `content.txt`; if the editor name contains `vi`, it uses a split-window command sequence (`-c 'vsp|bn'`) to open both files conveniently.

## Dependencies
- POSIX shell.
- External tools: `tmux`, `watch`, `cmake`, and the configured editor.
- `match.cmake` in the current working directory.

## Integration Points
- Orchestrates the developer-facing UX for `match.cmake`.
- Assumes `re.txt` and `content.txt` will be edited in place while the lower pane reruns the matcher.

## Risks
- Uses `which`, whose availability and output conventions can vary slightly across environments.
- Hard requirement on `tmux` makes the workflow unusable in plain terminals or CI.
- The `*vi*` heuristic is intentionally loose and could misclassify uncommon editor names.

## Test/Build Signals
- No formal tests exist.
- The operational signal is end-to-end: the split pane appears, the watcher reruns every second, and edits to `re.txt` or `content.txt` update the output without restarting the script.
