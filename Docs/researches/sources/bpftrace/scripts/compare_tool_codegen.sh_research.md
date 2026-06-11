# Research: sources/bpftrace/scripts/compare_tool_codegen.sh

Source group: `group-004687-8d07c87bf02f`
Grouped report: `Docs/researches/groups/group-004687-8d07c87bf02f_research.md`

## `sources/bpftrace/scripts/compare_tool_codegen.sh`
Purpose: diff generated IR/debug output for shipped `.bt` tools across two `bpftrace` binaries. Key behavior: resolves binaries with `command -v`, toggles `-d` vs `-dd` via `AFTER_OPT`, normalizes timestamp-sensitive `%get_ns` lines in `fix_timestamp()`, hashes outputs with `sha1sum`, and emits unified diffs. Dependencies/integration: shell, `sha1sum`, `awk`, `diff`, tool directory layout; useful for compiler/codegen regressions. Risks/study notes: failure handling is coarse because both runs share one `$?` check; unquoted glob/`cd` usage is shell-fragile; timestamp normalization is narrow and may miss other nondeterminism.
