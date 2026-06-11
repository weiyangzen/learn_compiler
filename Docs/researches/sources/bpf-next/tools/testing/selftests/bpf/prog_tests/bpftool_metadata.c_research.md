# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/bpftool_metadata.c

Source group: `group-004578-bd51568a608a`
Grouped report: `Docs/researches/groups/group-004578-bd51568a608a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/bpftool_metadata.c`
- Purpose: verifies bpftool exposes BPF program metadata from `.rodata`/metadata maps in both plain-text and JSON output.
- Important symbols: `run_test()`, `check_metadata()`, and `tests[]` for `metadata_unused.bpf.o` and `metadata_used.bpf.o`.
- Dependencies/config: uses bpftool helpers, a temporary bpffs dir, program pinning, and checks the metadata map name `metadata.rodata`.
- Integration role: tests the user-visible reporting layer, not runtime execution: load program, show pinned prog, parse output tokens, and confirm the metadata map is discoverable by name.
- Risks/study notes: output-token matching is intentionally lightweight and format-sensitive. The two fixtures differ only in expected metadata values, which makes this a clean CLI-output regression test.
