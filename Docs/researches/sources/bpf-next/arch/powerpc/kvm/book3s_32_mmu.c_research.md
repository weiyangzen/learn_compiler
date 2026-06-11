# Research: sources/bpf-next/arch/powerpc/kvm/book3s_32_mmu.c

Source group: `group-000827-210c00e4079b`
Grouped report: `Docs/researches/groups/group-000827-210c00e4079b_research.md`

## `sources/bpf-next/arch/powerpc/kvm/book3s_32_mmu.c`
- Purpose: Guest-visible 32-bit Book3S MMU emulation for PR-style translation: BATs, segment registers, hashed PTE lookup, and MMU op wiring.
- Important symbols/config:
  - Segment-register helpers: `sr_vsid`, `sr_valid`, `sr_ks`, `sr_kp`, `find_sr()`.
  - Translation flow:
    - `kvmppc_mmu_book3s_32_xlate_bat()`
    - `kvmppc_mmu_book3s_32_xlate_pte()`
    - `kvmppc_mmu_book3s_32_xlate()`
  - Hash table math: `kvmppc_mmu_book3s_32_get_pteg()`, `..._get_ptem()`.
  - Address-space identity helpers: `..._ea_to_vp()`, `..._esid_to_vsid()`.
  - MMU op table populated in `kvmppc_mmu_book3s_32_init()`.
- Dependencies/integration:
  - Reads guest PTEGs via `copy_from_user()` from guest memory/HVA mappings.
  - Cooperates with host shadow-MMU code in `book3s_32_mmu_host.c`.
- Risks:
  - Permission decoding is subtle and combines SR key bits with PTE PP bits.
  - Magic-page override sets `pte->raddr` using existing `pte->raddr` low bits; worth scrutinizing during bug study.
  - Single-byte PTE A/C-bit updates intentionally mimic hardware.
- Study notes:
  - Separate “guest translation semantics” here from “host shadow insertion” in the host MMU file.
