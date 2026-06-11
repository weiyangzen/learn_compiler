# Research: sources/bpf-next/arch/mips/mm/tlbex.c

Source group: `group-000794-8bf78340021e`
Grouped report: `Docs/researches/groups/group-000794-8bf78340021e_research.md`

## `sources/bpf-next/arch/mips/mm/tlbex.c`
- Purpose: runtime synthesis engine for MIPS TLB refill/load/store/modify handlers plus supporting page-walker and XPA/HTW setup.
- Important symbols/config: key state includes `mips_xpa_disabled`, `handler_reg_save[]`, `scratch_reg`, `pgd_reg`, labels/relocs buffers, and handler code buffers. Major builders include `build_*refill_handler`, `build_*tlb*_handler`, `build_setup_pgd`, `build_get_pmde64/build_get_pgde32`, `build_update_entries`, hugepage helpers, HTW/XPA configuration, and `build_tlb_refill_handler()`. Boot params `noxpa` and many `cpu_has_*`/config branches materially change emitted code.
- Dependencies/integration: consumes reserved text slots from `tlb-funcs.S`, slow paths from `tlbex-fault.S`, and the micro-assembler API from `uasm*.c`. It is the bridge between MM metadata layout and exception-time execution.
- Risks/study notes: this is one of the highest-risk files in the subset. Correctness depends on CPU errata workarounds, branch-delay accounting, page-table folding configuration, hugepage/XPA/HTW modes, and code-size fitting into fixed exception slots.
