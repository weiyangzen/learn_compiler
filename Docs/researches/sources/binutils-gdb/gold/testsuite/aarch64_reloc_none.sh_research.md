# Research: sources/binutils-gdb/gold/testsuite/aarch64_reloc_none.sh

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/aarch64_reloc_none.sh`
Shell oracle for the previous assembly: it greps output to ensure `foo` survives and `bar` is discarded under `--gc-sections`. It depends on a textual dump file `aarch64_reloc_none.stdout`; brittleness is high because symbol-name formatting changes would fail the test even if semantics stay correct.
