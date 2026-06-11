# Research: sources/bpf-next/arch/arm64/include/asm/hw_breakpoint.h

Source group: `group-000727-8a5d3c44d6c5`
Grouped report: `Docs/researches/groups/group-000727-8a5d3c44d6c5_research.md`

## `sources/bpf-next/arch/arm64/include/asm/hw_breakpoint.h`
Purpose: hardware breakpoint/watchpoint control structures, encoders, and API declarations. Key symbols: `arch_hw_breakpoint_ctrl`, `arch_hw_breakpoint`, `encode_ctrl_reg()`, debug-register numbering/macros, `get_num_brps()`, `get_num_wrps()`. Depends on CPUID feature sanitization, hyp-mode detection, sysregs, and perf/breakpoint code elsewhere; integrates with perf HW breakpoints and ptrace stepping. Risks/study: EL2/hyp mode changes privilege encoding via `DBG_HMC_HYP`, so raw control values are context-sensitive.
