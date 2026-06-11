# Research: sources/bpf-next/arch/powerpc/include/asm/book3s/64/kup.h

Source group: `group-000810-e75e84fb258d`
Grouped report: `Docs/researches/groups/group-000810-e75e84fb258d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/book3s/64/kup.h`
Purpose: KUAP/KUEP implementation for Book3S/64 using AMR/IAMR, with both assembly and C helpers.

Important symbols/configuration: AMR masks (`AMR_KUAP_BLOCK_READ/WRITE`, `AMR_KUEP_BLOCKED`), assembly macros for save/restore/lock, C helpers `kuap_user_restore`, `__kuap_kernel_restore`, `allow_user_access`, `prevent_user_access_return`, `restore_user_access`, `__bad_kuap_fault`.

Dependencies: `CONFIG_PPC_PKEY`, `CONFIG_PPC_KUAP`, `MMU_FTR_*` feature tests, `current->thread.regs`, static key `uaccess_flush_key`.

Integration role: Enforces kernel/user access protection on 64-bit systems and coordinates exception entry/exit, usercopy windows, and optional PKEY coexistence.

Risks: Correct CSI/isync placement is security-critical. Behavior differs when PKEY, KUAP, or KUEP features are absent; some helpers intentionally return blocked-state sentinels even when hardware support is missing.

Study notes: Assembly macros mirror the C helpers; both are needed to understand trap entry/return behavior.
