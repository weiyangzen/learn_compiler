# Research: sources/bpf-next/arch/mips/mm/tlbex-fault.S

Source group: `group-000794-8bf78340021e`
Grouped report: `Docs/researches/groups/group-000794-8bf78340021e_research.md`

## `sources/bpf-next/arch/mips/mm/tlbex-fault.S`
- Purpose: assembly slow-path page-fault trampolines used by generated TLB handlers.
- Important symbols/config: macro `tlb_do_page_fault` builds `tlb_do_page_fault_0` and `_1`, saving full state, storing `CP0_BADVADDR` into `PT_BVADDR`, then calling `do_page_fault(write_flag)` and returning through `ret_from_exception`.
- Dependencies/integration: `tlbex.c` branches to these symbols when fastpath checks fail.
- Risks/study notes: minimal but ABI-sensitive; stack frame layout must match `SAVE_ALL`/`PT_*` conventions.
