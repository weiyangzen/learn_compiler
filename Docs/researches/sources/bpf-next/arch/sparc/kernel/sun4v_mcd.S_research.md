# Research: sources/bpf-next/arch/sparc/kernel/sun4v_mcd.S

Source group: `group-000892-c894720ca38c`
Grouped report: `Docs/researches/groups/group-000892-c894720ca38c_research.md`

## `sources/bpf-next/arch/sparc/kernel/sun4v_mcd.S`
- Purpose: tiny trap stub for sun4v “memory corruption detected precise” exceptions.
- Important symbols: `sun4v_mcd_detect_precise`, `sun4v_mem_corrupt_detect_precise`, `rtrap`.
- Dependencies: trap frame layout (`PTREGS_OFF`) and a C handler that consumes regs plus `%l4/%l5` state.
- Integration/risk/study: pure assembly-to-C bridge; behavior is entirely delegated to `sun4v_mem_corrupt_detect_precise()`.
