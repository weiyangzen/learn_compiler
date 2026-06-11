# Research: sources/bpf-next/arch/powerpc/kernel/vdso/vdso32.lds.S

Source group: `group-000826-3b58d526b068`
Grouped report: `Docs/researches/groups/group-000826-3b58d526b068_research.md`

## `sources/bpf-next/arch/powerpc/kernel/vdso/vdso32.lds.S`
- Purpose: linker script for the 32-bit PowerPC vDSO shared object.
- Important symbols/config: defines one RX PT_LOAD plus PT_NOTE/PT_DYNAMIC/PT_GNU_EH_FRAME, places fixup sections (`__ftr_fixup`, `__mmu_ftr_fixup`, `__lwsync_fixup`, optional `__fw_ftr_fixup`), exports the public symbol version set, and aliases `VDSO_sigtramp*`.
- Integration/risk/study notes: this controls final memory layout, exported ABI, and discard policy. Any section-name or symbol-name change must stay aligned with `vdso.c`, offset-generator scripts, and userspace expectations.
