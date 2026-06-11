# Research: sources/bpf-next/arch/powerpc/kvm/emulate_loadstore.c

Source group: `group-000832-22cbe89061ed`
Grouped report: `Docs/researches/groups/group-000832-22cbe89061ed_research.md`

## `sources/bpf-next/arch/powerpc/kvm/emulate_loadstore.c`
- Purpose: generic trapped load/store emulation, especially for MMIO and for FP/VMX/VSX register formats and update-form addressing.
- Important symbols/config: `kvmppc_emulate_loadstore()` uses `analyse_instr()` to classify load/store forms and delegates actual access to `kvmppc_handle_load*()` / `kvmppc_handle_store()` / vector-specialized helpers. `CONFIG_PPC_FPU`, `CONFIG_ALTIVEC`, and `CONFIG_VSX` gate substantial paths.
- Dependencies: depends on MMIO completion helpers in `powerpc.c`, instruction analysis support from `asm/sstep.h`, and backend `giveup_ext` hooks for lazy FP/vector state.
- Integration role: this is the common slow path when a guest memory access traps and must be replayed in software.
- Risks: vector/MMIO sequencing uses per-vCPU counters and offsets, so partial completion across exits is stateful. Incorrect capability checks can turn missing FP/VSX/VMX enablement into silent state corruption instead of correct unavailable exceptions.
- Study notes: study the per-instruction metadata flow: decode -> set `vcpu->arch.mmio_*` fields -> common MMIO machinery in `powerpc.c`.
