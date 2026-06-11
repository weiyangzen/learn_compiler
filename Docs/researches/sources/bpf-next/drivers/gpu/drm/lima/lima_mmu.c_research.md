# Research: sources/bpf-next/drivers/gpu/drm/lima/lima_mmu.c

Source group: `group-001702-f06d6836f067`
Grouped report: `Docs/researches/groups/group-001702-f06d6836f067_research.md`

## `sources/bpf-next/drivers/gpu/drm/lima/lima_mmu.c`
Purpose: MMU IP management for GP/PP address translation and fault handling. Key symbols: `lima_mmu_send_command` polling macro, IRQ handler logging page faults and bus errors, hardware init/reset/paging enable, TLB flush, VM switch, and page-fault resume. Dependencies: VM page directory DMA address, scheduler pipe MMU-error callback, IRQ framework, MMU registers. Integration role: each GP/PP MMU is initialized with the empty VM, switched to task VMs during execution elsewhere, and resumes scheduler error handling on faults. Risks/study notes: `ppmmu_bcast` is a special no-op instance; page-fault recovery resets to the empty VM rather than restoring a task VM here. The DTE write test in init is a hardware sanity check.
