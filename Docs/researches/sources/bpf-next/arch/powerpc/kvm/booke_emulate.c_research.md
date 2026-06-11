# Research: sources/bpf-next/arch/powerpc/kvm/booke_emulate.c

Source group: `group-000831-b5a6abc8434c`
Grouped report: `Docs/researches/groups/group-000831-b5a6abc8434c_research.md`

## `sources/bpf-next/arch/powerpc/kvm/booke_emulate.c`
- Purpose: emulates privileged BookE instructions and SPR accesses that trap out of the guest, including return-from-interrupt forms, MSR manipulation, and debug/timer/system register accesses.
- Important symbols: `kvmppc_booke_emulate_op()` handles `rfi/rfci/rfdi`, `mfmsr`, `mtmsr`, `wrtee`, and `wrteei`; `kvmppc_booke_emulate_mtspr()` and `kvmppc_booke_emulate_mfspr()` implement a large SPR switch over guest-visible architectural state.
- Integration role: called from the BookE exit path when instruction emulation is needed; updates `vcpu->arch` fields that are later consumed by the core run loop and interrupt delivery logic.
- Dependencies: relies on disassembly helpers (`get_op`, `get_xop`, register field extractors), `booke.h` state helpers, and direct manipulation of `vcpu->arch.shared`, debug regs, TSR/TCR, and IVOR tables.
- Risks: unsupported opcodes or SPRs return `EMULATE_FAIL`, which escalates into program interrupt or userspace-visible failure; debug SPR writes are blocked when userspace owns guest debugging, so debug ownership is a critical behavioral split.
- Study notes: this file is primarily a state mutation table. It is easiest to read by grouping cases into interrupt-return, MSR control, debug SPRs, timer SPRs, and IVPR/IVOR routing registers.
