# Research: sources/binutils-gdb/sim/m32r/decode.h

Source group: `group-000621-87c6b3f64979`
Grouped report: `Docs/researches/groups/group-000621-87c6b3f64979_research.md`

## `sources/binutils-gdb/sim/m32r/decode.h`
- Purpose: public decode interface and enum definitions for `m32rbf`.
- Important symbols: `m32rbf_decode`, `m32rbf_init_idesc_table`, semantic-table init hooks, `M32RBF_INSN_TYPE`, `M32RBF_SFMT_TYPE`, and function-unit/profiling handler declarations.
- Dependencies: relies on types like `SIM_CPU`, `IADDR`, `CGEN_INSN_WORD`, `ARGBUF`, and `IDESC` coming from included simulator headers elsewhere.
- Integration role: this header is the stable contract between generated decode code and user-written model/semantic code. The enum values index `IDESC` tables and profiling/timing arrays.
- Risks: enum ordering is ABI-relevant within the generated simulator; any mismatch against generated tables or model timing arrays would break decode/execute correspondence.
- Study notes: the function-unit declarations show the visible execution-model categories for this family: `store`, `load`, `cti`, `mac`, `cmp`, and generic `exec`, plus a `test` model.
