# Research: sources/bpf-next/arch/arm64/kernel/vdso32/vdso.lds.S

Source group: `group-000734-2c13c506509f`
Grouped report: `Docs/researches/groups/group-000734-2c13c506509f_research.md`

## `sources/bpf-next/arch/arm64/kernel/vdso32/vdso.lds.S`
Purpose: linker script for the compat 32-bit vDSO. It creates a single RX PT_LOAD, includes ARM-specific text glue/exidx/attributes sections, exports only the compat vDSO time symbols, and discards writable data/bss. Dependencies are compat vvar definitions and ARM ELF section conventions. Risks: exported symbols are part of the user ABI, and ARM-specific unwind/glue sections make layout more fragile than the 64-bit script.
