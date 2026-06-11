# Research: sources/bpf-next/include/asm-generic/vmlinux.lds.h

Source group: `group-003713-5d494cc331bb`
Grouped report: `Docs/researches/groups/group-003713-5d494cc331bb_research.md`

## `sources/bpf-next/include/asm-generic/vmlinux.lds.h`
Purpose: the generic macro library for building architecture linker scripts, defining section layout, symbol boundaries, feature-gated data tables, discard rules, debug sections, and per-CPU placement. Key symbols/config: major macros include `TEXT_MAIN`, `RO_DATA()`, `RW_DATA()`, `INIT_*`, `BSS_SECTION()`, `PERCPU_SECTION()`, `NOTES`, `BTF`, `ORC_UNWIND_TABLE`, `MCOUNT_REC`, many config-driven tables (`OF_TABLE`, `LSM_TABLE`, `KUNIT_*`, etc.), and discard policy via `DISCARDS`; `LOAD_OFFSET`, `RO_EXCEPTION_TABLE_ALIGN`, `EMITS_PT_NOTE`, and many `CONFIG_*` options reshape layout. Dependencies/integration: this is consumed directly by arch linker scripts and by subsystems that place objects into custom ELF sections expected here. Risks/study notes: section order and alignment are correctness-critical; comments document ambiguity with `-ffunction-sections` naming like `.text.startup`, and many symbol ranges (`__start_*`, `__stop_*`) form ABI contracts for runtime scanners.
