# Research: sources/bpf-next/arch/x86/include/asm/fpu/types.h

Source group: `group-000914-ea8e2dfdd91a`
Grouped report: `Docs/researches/groups/group-000914-ea8e2dfdd91a_research.md`

## `sources/bpf-next/arch/x86/include/asm/fpu/types.h`
Core data-model header for x86 FPU/XSTATE: legacy `fregs_state`, `fxregs_state`, software emulation state, `enum xfeature`, per-component XSAVE structs, `fpstate`, `fpu`, guest FPU containers, and boot-time config structs. This is the structural ABI backbone for context switching, ptrace, signal handling, and KVM; study bitmask coverage, packed/aligned layout, and the “nothing after dynamic tail” rules on `fpstate`/`fpu`.
