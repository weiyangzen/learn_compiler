# Research: sources/binutils-gdb/gdb/dtrace-probe.c

Source group: `group-000296-24ba53704bf4`
Grouped report: `Docs/researches/groups/group-000296-24ba53704bf4_research.md`

## `sources/binutils-gdb/gdb/dtrace-probe.c`
Purpose: parses ELF DOF payloads to expose DTrace USDT probes as GDB static probes, including argument typing and enable/disable support. Important symbols: `dtrace_probe`, `dtrace_static_probe_ops`, `dtrace_process_dof`, `dtrace_process_dof_probe`, DOF structs/enums/macros (`DOF_UINT`, `DTRACE_DOF_SECT`), and probe methods like `evaluate_argument`, `compile_to_ax`, `enable`, `disable`. Dependencies: ELF/BFD section access, `probe` framework, expression parsing/evaluation, `gdbarch` DTrace hooks, inferior state, and agent-expression generation. Integration role: plugs DTrace into GDB’s generic static-probe commands (`info probes`, enable/disable) by translating DOF metadata into `probe` objects. Risks/study notes: validation is shallow and mostly complaint-based, string/offset tables are trusted after minimal checks, argument expressions fall back to `long` when parsing fails, and enable/disable support is only meaningful if arch hooks exist and an inferior is live.
