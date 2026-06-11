# Research: sources/binutils-gdb/sim/igen/misc.h

Source group: `group-000618-c66c546423f2`
Grouped report: `Docs/researches/groups/group-000618-c66c546423f2_research.md`

## `sources/binutils-gdb/sim/igen/misc.h`
- Purpose: shared declarations/macros for the `igen` utility layer.
- Key symbols/config: instruction-size constants, `line_ref`, `error_func`, `ERROR`/`ASSERT` macros that inject filtered filename and line number, `ZALLOC`/`NZALLOC`, `name_map`, conversion helpers.
- Dependencies/integration: pulls in `filter_host.h` for `filter_filename`; all `igen` sources include this for assertions, allocation, and line-tracking.
- Risks/study notes: `ERROR`/`ASSERT` terminate via `error`; code using them is not recovery-oriented. `default_insn_bit_size`/`max_insn_bit_size` are shared policy constants for generator code, not target runtime definitions.
