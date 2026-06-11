# Research: sources/bpf-next/tools/testing/selftests/arm64/bti/Makefile

Source group: `group-004573-6df9a1b3252d`
Grouped report: `Docs/researches/groups/group-004573-6df9a1b3252d_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/bti/Makefile`
Purpose: builds paired BTI and non-BTI freestanding binaries for indirect-branch landing-pad tests. Important configuration is `CFLAGS_BTI` vs `CFLAGS_NOBTI`, per-suffix object rules, object lists for `btitest` and `nobtitest`, and static `-nostdlib` linking. Integration role: ensures identical test logic is available in both ELF property modes so runtime BTI behavior can be contrasted. Study note: the link rule for `nobtitest` still uses `$(CFLAGS_BTI)` at link time, so the per-object compile flags are what really differentiate BTI behavior.
