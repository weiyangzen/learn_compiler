# Research: sources/coccinelle/tools/splitpatch.ml

## Purpose
`splitpatch.ml` turns one patch file into a set of per-recipient mail-ready patch files. It reads local sender configuration, splits unified diffs by affected file, resolves maintainers and subsystem groupings from a Linux tree, synthesizes subjects from git history, and emits a send-email command script plus optional cover letter.

## Important APIs/Data Structures
- Global refs hold mutable configuration: `from`, `git_tree`, `git_options`, `not_linux`, `prefix_before`, `prefix_after`, and merge mode flags.
- Shell helpers `cmd_to_list`, `cmd_to_list_and_status`, and command builders such as `maintainer_command`, `subject_command`, `affected_files`, and `checkpatch_command` form the integration surface to `git`, kernel scripts, and external tools.
- `get_template_information` and `get_info` parse companion message and info files into subject/message metadata and a `Hashtbl` keyed by file path.
- `split_patch` parses a unified diff into `(file * string list) list`, tracking hunk sizes to preserve patch boundaries correctly.
- `resolve_maintainers` builds a `Hashtbl` keyed by `(subsystems, maintainers)` whose values cluster files by common path prefixes.
- `make_message_files`, `make_cover_file`, and `generate_command` are the output pipeline.

## Control Flow
Startup parses CLI flags, derives `<patch>.msg` and `<patch>.info`, and loads sender/tree configuration from the template, `.git/config`, and `~/.splitpatch`. It then parses template sections, loads file-specific annotations, and calls `split_patch` on the input patch. Depending on merge mode, patches are grouped by directory or maintainer cluster, then `resolve_maintainers` enriches each group via `get_maintainer.pl`. Subject lines are inferred by intersecting tagged git log subjects across touched files. Finally the tool writes numbered patch emails, optionally writes a cover letter, runs `checkpatch.pl` on each generated message, and emits a `.cmd` wrapper for `git send-email`.

## Dependencies
- OCaml `Unix`, `Str`, `Filename`, `Sys`, and `Hashtbl`.
- External tools: `git`, `grep`, `date`, `diffstat`, `/bin/rm`, `scripts/get_maintainer.pl`, and `scripts/checkpatch.pl`.
- Repository-local conventions: message template files, `.splitpatch`, and a Linux source tree.

## Integration Points
- Consumes patch, message, and info files adjacent to the input patch.
- Uses Linux maintainer scripts and git history from `git_tree` to drive recipient selection and subject generation.
- Produces patch mail files, an optional `.cover`, and a `.cmd` file intended for email submission workflows.

## Risks
- Command construction is shell-string based, so unusual file names or config values can break commands or create injection risk.
- The parser assumes standard unified diff formatting and can fail on unexpected diffstat/prologue content.
- Subject inference depends on git history shape and tag formatting; empty or noisy histories degrade results.
- Maintainer resolution silently falls back to synthetic `unknownN` recipients, which can hide routing failures.

## Test/Build Signals
There are no inline tests in this file. Build signal is basic OCaml compilation plus successful execution against a kernel-like tree with `get_maintainer.pl`, `checkpatch.pl`, and `diffstat` available. Runtime warnings on failed `checkpatch` and missing maintainers are the main operational signals.
