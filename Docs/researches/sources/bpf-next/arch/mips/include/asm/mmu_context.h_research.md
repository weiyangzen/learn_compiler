# Research: sources/bpf-next/arch/mips/include/asm/mmu_context.h

Source group: `group-000776-f21a814196cb`
Grouped report: `Docs/researches/groups/group-000776-f21a814196cb_research.md`

## `sources/bpf-next/arch/mips/include/asm/mmu_context.h`
Purpose: MIPS MMU context lifecycle and switch logic: TLB-miss handler setup, ASID/MMID management, `switch_mm`, and context dropping.

Important symbols/configuration:
- `htw_set_pwbase()` and `TLBMISS_HANDLER_SETUP_*` coordinate software PGD state with hardware page-table walker support.
- `MMID_KERNEL_WIRED` reserves MMID 0 so `ginvt` invalidation does not evict kernel wired entries.
- `asid_version_mask()`, `asid_first_version()`, `cpu_context()`, `set_cpu_context()`, `cpu_asid()` abstract ASID/MMID handling.
- `init_new_context()`, `switch_mm()`, `destroy_context()`, `drop_mmu_context()` are the key lifecycle hooks.

Dependencies:
- Includes scheduler/mm/smp headers plus MIPS barriers, cacheflush, delay-slot emulation, `ginvt`, hazards, and TLB flush support.
- Relies on external symbols/functions such as `cpu_has_htw`, `cpu_has_mmid`, `cpu_data[]`, `get_new_mmu_context()`, `check_switch_mmu_context()`, `ginvt_mmid()`.

Integration role:
- This is the architecture half of `mmu_context` handling for task switches and TLB invalidation.
- It updates per-mm CPU masks, coordinates hardware table walkers, and decides when to invalidate versus reallocate context identifiers.

Risks:
- Context handling is interrupt-sensitive; most paths save/restore local IRQs and assume hazard helpers are correct.
- `drop_mmu_context()` has three distinct behaviors depending on MMID support and activity state; subtle bugs here would manifest as stale translations or over-invalidation.
- Fast-path TLB miss setup differs with `CONFIG_MIPS_PGD_C0_CONTEXT`, so configuration changes affect exception-path state layout.

Study notes:
- The most important control split is `cpu_has_mmid` versus legacy per-CPU ASIDs.
- Follow `switch_mm()` and `drop_mmu_context()` together to understand steady-state and teardown behavior.
