# Research: sources/bpf-next/arch/x86/include/asm/spec-ctrl.h

Source group: `group-000917-9fcdd6575a3e`
Grouped report: `Docs/researches/groups/group-000917-9fcdd6575a3e_research.md`

## `sources/bpf-next/arch/x86/include/asm/spec-ctrl.h`
- Speculation-control interface. Declares guest/host SPEC_CTRL switching, AMD LS_CFG support, TIF<->SPEC_CTRL conversion helpers, and direct bare-metal update helper `__update_spec_ctrl()`.
- Integration covers context switch, virtualization, SMT mitigations, and current-thread speculation flags. Risk: bit translations must stay aligned with `thread_info.h` constants and MSR definitions; misuse in noinstr or guest contexts would be hazardous.
