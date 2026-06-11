# Research: sources/bpftrace/tests/dwarf_common.h

Source group: `group-004699-dce87e5b12ae`
Grouped report: `Docs/researches/groups/group-004699-dce87e5b12ae_research.md`

## `sources/bpftrace/tests/dwarf_common.h`
- Purpose: shared fixture that writes embedded DWARF test executable bytes to a temp file and makes it executable.
- Key symbols: `test_dwarf` owns `TempFile`, stores `path`, exposes `bin_`, and calls `chmod(0755)`.
- Integration/risk/study notes: supports real-user-info / DWARF attachpoint and field-analysis tests without external binaries. Like `btf_common.h`, it relies on temp-file lifecycle and process-local filesystem state.
