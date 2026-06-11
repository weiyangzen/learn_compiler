# Research: sources/binutils-gdb/gprof/symtab.h

Source group: `group-000453-e643c65a5217`
Grouped report: `Docs/researches/groups/group-000453-e643c65a5217_research.md`

## `sources/binutils-gdb/gprof/symtab.h`
Purpose: defines the core symbol-table model used across profiling, output, and filtering.

Important symbols: `Sym` with address range, source mapping, per-basic-block counts, histogram stats, call-graph state, and linkage fields; `Sym_Table`; lookup/finalize/init APIs.

Dependencies/integration: central ABI between `corefile`, histogram code, call-graph code, symbol-ID filters, and output.

Risks/study notes: `Sym` is a broad shared struct with many mutable fields; callers rely on convention about which subfields are valid at each stage.
