# Research: sources/binutils-gdb/sim/common/cgen-utils.c

Source group: `group-000598-ad0dd5c8976c`
Grouped report: `Docs/researches/groups/group-000598-ad0dd5c8976c_research.md`

## `sources/binutils-gdb/sim/common/cgen-utils.c`
- Purpose: assorted CGEN support code spanning mode-name tables, virtual instructions, fallback DI arithmetic, rotates, and fatal RTL error reporting.
- Important symbols/config: `cgen_mode_names`, `cgen_virtual_insn_table`, `cgen_insn_name`, `cgen_cpu_max_extra_bytes`, `ROR*`/`ROL*`, `cgen_rtx_error`.
- Dependencies/integration: supplies runtime helpers referenced by generated code and common engine code; includes inline instantiations from `cgen-mem.h` and `cgen-ops.h`.
- Risks: DI fallback implementations are only built under `DI_FN_SUPPORT`; rotate helpers assume nonzero shifts are in-range.
- Study notes: good place to find “missing” common functions that generated code references but does not define.
