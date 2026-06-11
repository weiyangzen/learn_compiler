# Research: sources/bpf-next/arch/arm/mm/fault.c

Source group: `group-000714-c1fee8538a48`
Grouped report: `Docs/researches/groups/group-000714-c1fee8538a48_research.md`

## `sources/bpf-next/arch/arm/mm/fault.c`
Purpose: main ARM data/prefetch abort dispatch, user/kernel page-fault handling, vmalloc fault fixups, and fault-code table registration. Important symbols/config: `show_pte()`, `do_page_fault()`, `do_translation_fault()`, `do_DataAbort()`, `do_PrefetchAbort()`, `hook_fault_code()`, `hook_ifault_code()`, kernel/user split helpers, TTBR0 PAN check `ttbr0_usermode_access_allowed()`, and early async-abort unmasking via `early_abt_enable()`. Integration/risk/study notes: this is the central exception-path bridge from assembly abort entry into Linux MM and signal delivery; risky areas are interrupt-state transitions, vmalloc fault copying from `init_mm`, and arch-specific exceptions like PAN, kfence faults, and branch-predictor hardening for user faults into kernel addresses.
