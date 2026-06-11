# Research: sources/bpf-next/arch/powerpc/kernel/vector.S

Source group: `group-000826-3b58d526b068`
Grouped report: `Docs/researches/groups/group-000826-3b58d526b068_research.md`

## `sources/bpf-next/arch/powerpc/kernel/vector.S`
- Purpose: low-level VMX/VSX save/restore helpers, altivec unavailable recovery paths, and FP-based implementations of vector floating operations used by emulation.
- Important symbols/config: exports `load_vr_state`, `store_vr_state`, `load_up_altivec`, `save_altivec`, optional `load_up_vsx`, and arithmetic helpers like `vaddfp`, `vsubfp`, `vmaddfp`, `vnmsubfp`, `vrefp`, `vrsqrtefp`. It manipulates MSR bits, thread flags like `THREAD_LOAD_VEC`/`THREAD_USED_VR`, and PACA state.
- Integration/risk/study notes: integrates with exception paths (`traps.c`) and `vecemu.c`. Correctness depends on ABI-preserved registers and exact lazy-restore protocol; the internal `fpenable`/`fpdisable` helpers are not C-callable by design.
