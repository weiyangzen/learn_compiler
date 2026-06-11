# Research: sources/bpf-next/arch/mips/kvm/tlb.c

Source group: `group-000790-b869ddd318a1`
Grouped report: `Docs/researches/groups/group-000790-b869ddd318a1_research.md`

## `sources/bpf-next/arch/mips/kvm/tlb.c`
- Purpose: low-level TLB helpers for guest/root TLB invalidation, guest TLB lookup/save/load, GuestID handling, and Loongson guest TLB clear operations.
- Important symbols/config: exported `GUESTID_*` globals, `kvm_vz_host_tlb_inv()`, `kvm_vz_guest_tlb_lookup()`, `kvm_vz_local_flush_roottlb_all_guests()`, `kvm_vz_local_flush_guesttlb_all()`, `kvm_vz_save_guesttlb()`, `kvm_vz_load_guesttlb()`, Loongson clear helpers.
- Dependencies/integration: directly manipulates root and guest CP0 TLB registers, uses `htw_stop()/start()`, GuestCtl1 RID/ID conventions, current CPU TLB geometry, and is called from MMU/VZ paths.
- Risks/study notes: extremely hardware-sensitive. Root GuestID switching around HTW/TLB operations is central to correctness. Guest TLB lookup reconstructs GPA from EntryLo/PageMask and explicitly ignores XPA split-PFN complications.
