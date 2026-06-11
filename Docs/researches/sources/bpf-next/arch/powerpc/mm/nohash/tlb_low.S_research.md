# Research: sources/bpf-next/arch/powerpc/mm/nohash/tlb_low.S

Source group: `group-000837-0ea76ff4b244`
Grouped report: `Docs/researches/groups/group-000837-0ea76ff4b244_research.md`

## `sources/bpf-next/arch/powerpc/mm/nohash/tlb_low.S`
Architecture-specific assembly implementations of low-level TLB invalidation and e500 CAM loading. The file multiplexes by platform: 44x/47x implement `__tlbil_va`, `_tlbil_all`, and optional `_tlbivax_bcast`; PPC85xx and Book3E_64 implement PID/VA/global invalidations with MAS6/TLBILX sequences; e500 additionally provides `loadcam_entry` and `loadcam_multi` to materialize `TLBCAM[]` entries into hardware.

Dependencies are heavy on MMU feature fixups, SPR conventions, and platform errata handling. Integration role is foundational because all higher-level TLB flush code and CAM boot mapping call into these entry points. Study notes: interrupt masking around MMUCR/MAS access is a recurring requirement, and `loadcam_multi` uses an alternate-space trampoline so remapping the currently executing translation is safe.
