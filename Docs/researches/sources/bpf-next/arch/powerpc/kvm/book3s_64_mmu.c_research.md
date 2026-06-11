# Research: sources/bpf-next/arch/powerpc/kvm/book3s_64_mmu.c

Source group: `group-000827-210c00e4079b`
Grouped report: `Docs/researches/groups/group-000827-210c00e4079b_research.md`

## `sources/bpf-next/arch/powerpc/kvm/book3s_64_mmu.c`
- Purpose: Guest-visible 64-bit Book3S MMU emulation for PR/hash guests, centered on SLB tracking and HPTE lookup.
- Important symbols/config:
  - SLB handling: `kvmppc_mmu_book3s_64_find_slbe()`, `..._slbmte`, `..._slbie`, `..._slbia`, `..._slbmfee`, `..._slbmfev`, `..._slbfee`.
  - Translation helpers: `..._ea_to_vp()`, `..._get_pteg()`, `..._get_avpn()`, `decode_pagesize()`, `..._xlate()`.
  - `..._esid_to_vsid()` computes guest-vsid identity plus host-page-size hint bits like `VSID_64K`.
  - `kvmppc_mmu_book3s_64_init()` wires MMU ops and marks `BOOK3S_HFLAG_SLB`.
- Dependencies/integration:
  - Reads guest HPTEs from guest memory/HVA or directly via HVA in PAPR mode.
  - Works with host shadow MMU code in `book3s_64_mmu_host.c`.
- Risks:
  - Mixed support for 4K/64K/16M pages and optional multi-page-size segments increases decoding complexity.
  - Magic-page and `disable_kernel_nx` exceptions bypass some normal semantics.
  - There is a debug print referencing `page` inside `..._get_pteg()` with no local definition in the visible snippet; worth checking in build context.
- Study notes:
  - Conceptually similar to the 32-bit file, but SLB state replaces SR/BAT emphasis.
  - Track where permissions come from: SLB key bits, HPTE PP bits, and NX bits.
