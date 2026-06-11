# Research: sources/bpf-next/arch/powerpc/kernel/vdso/cacheflush.S

Source group: `group-000826-3b58d526b068`
Grouped report: `Docs/researches/groups/group-000826-3b58d526b068_research.md`

## `sources/bpf-next/arch/powerpc/kernel/vdso/cacheflush.S`
- Purpose: vDSO implementation of `__kernel_sync_dicache(start, end)` for userspace cache management.
- Important symbols/config: uses feature fixups to fast-path coherent icache systems, otherwise reads cache block sizes from the vDSO datapage on PPC64 or uses compile-time `L1_CACHE_*` on PPC32. It emits `dcbst`, `sync`, `icbi`, and `isync`.
- Integration/risk/study notes: ABI-visible symbol exported through the vDSO linker scripts. Study the `BEGIN_FTR_SECTION` split because runtime patching changes control flow based on CPU coherency support.
