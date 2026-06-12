# Research: sources/coccinelle/parsing_cocci/patch_diff.ml

## Purpose
`patch_diff.ml` extracts changed-file and changed-line information from `git diff` output. It reshapes patch hunks into `diff_info` records filtered to source file extensions relevant to the current language mode.

## Important APIs/data structures
- `type diff_info = { file_name : string; line_no : (int * int) list }`
- Internal `patch_info = No_info | File_info of string list | Line_info of (int * int)`
- Public APIs:
  `getdiff : string -> diff_info list`
  `getpatchdiff : string -> string -> string -> diff_info list`
  `split : string -> string * string`
- Helpers:
  `get_root`, `fetch_file_name`, `fetch_line_number`, `extract_info`, `reorg`, `keepc`.

## Control flow
- `get_root` resolves the repository top-level via `git rev-parse --show-toplevel`.
- `final_info` and `final_patch_info` shell out to `git diff`, grep only `+++` and `@@` lines, and convert them into `patch_info` values.
- `reorg` groups `Line_info` hunks under the most recent `File_info` to produce one `diff_info` record per changed file.
- `keepc` filters the results to C or C++-relevant extensions depending on `Flag.c_plus_plus`.
- `split` parses `a..b` revision ranges, with a one-sided fallback converting `a` into `(a^, a)`.

## Dependencies
- Uses `Common.cmd_to_list` and `Sys.command` for shell interaction.
- Uses `Str` and `Stdcompat.String.split_on_char` for parsing diff lines.
- Consults `Flag.c_plus_plus` to determine valid file extensions.

## Integration points
- The module appears intended for tooling that needs to scope semantic patch application or analysis to files/line ranges affected by a Git diff.
- It depends on being run inside a Git checkout and on the availability of shell tools like `git` and `grep`.

## Risks
- Shell commands are constructed by string concatenation without escaping, so paths with spaces or shell-special characters are fragile.
- Diff parsing is regex-based and assumes a specific unified diff shape; unusual file names or diff formats may break extraction.
- `fetch_file_name` strips only final lowercase extensions in the regex, so uncommon naming patterns may be skipped.
- Runtime behavior depends on Git version for `--merge-base` support.

## Test/build signals
- Practical validation requires integration tests against real Git repositories and diff outputs.
- The conditional Git-version logic in `final_patch_info` is a concrete compatibility point worth regression testing.
