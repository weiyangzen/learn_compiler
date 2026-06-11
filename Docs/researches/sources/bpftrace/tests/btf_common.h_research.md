# Research: sources/bpftrace/tests/btf_common.h

Source group: `group-004699-dce87e5b12ae`
Grouped report: `Docs/researches/groups/group-004699-dce87e5b12ae_research.md`

## `sources/bpftrace/tests/btf_common.h`
- Purpose: shared test fixtures that materialize embedded BTF bytes into a temporary file and point `BPFTRACE_BTF` at it.
- Key symbols: `test_btf` and `test_bad_btf` use `TempFile::create()`, `write_all()`, `setenv()`, and `unsetenv()`.
- Integration/risk/study notes: enables environment-driven BTF loading paths in tests without external files. Risk is process-global env mutation; tests assume clean setup/teardown ordering.
