# Research: sources/bpf-next/arch/powerpc/kernel/head_book3s_32.S

Source group: `group-000820-3e1ef571f66d`
Grouped report: `Docs/researches/groups/group-000820-3e1ef571f66d_research.md`

## `sources/bpf-next/arch/powerpc/kernel/head_book3s_32.S`
Purpose: 32-bit Book3S boot/relocation/exception code for PMAC/PReP/CHRP-style systems, including OF/BootX trampoline paths, BAT/segment-register setup, 603/604 TLB miss handlers, SMP secondary start, and MMU/hash-table transitions. Important symbols are `__start`, `relocate_kernel`, `start_here`, `load_up_mmu`, `load_segment_registers`, `clear_bats`, and the 603 miss handlers (`InstructionTLBMiss`, `DataLoadTLBMiss`, `DataStoreTLBMiss`); behavior varies with `CONFIG_PPC_PMAC`, `CONFIG_PPC_OF_BOOT_TRAMPOLINE`, `CONFIG_SMP`, `CONFIG_PPC_BOOK3S_604`, and debug/display BAT options. Dependencies/integration: `head_32.h`, BAT state laid out in `BATS`, early hash table setup, OF/BootX entry conventions, and optional KVM handlers; risks are platform-specific entry assumptions, BAT invalidation ordering, mixed real/virtual execution, and special hash-page fast paths for 604.
