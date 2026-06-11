# Research: sources/bpf-next/arch/sparc/kernel/sun4v_ivec.S

Source group: `group-000892-c894720ca38c`
Grouped report: `Docs/researches/groups/group-000892-c894720ca38c_research.md`

## `sources/bpf-next/arch/sparc/kernel/sun4v_ivec.S`
- Purpose: assembly handlers for sun4v interrupt queues: CPU mondo, device mondo, resumable and non-resumable error queues.
- Important symbols: `sun4v_cpu_mondo`, `sun4v_dev_mondo`, `sun4v_res_mondo`, `sun4v_nonres_mondo`, queue head/tail ASI accesses, `cpu_mondo_counter`, `TRAP_LOAD_IRQ_WORK_PA`.
- Dependencies: per-CPU trap-block physical addresses, hypervisor queue layout, software interrupt registers, and C handlers `sun4v_resum_error()`, `sun4v_nonresum_error()`, overflow helpers.
- Integration role: drains hypervisor-fed queues, copies payloads into kernel buffers or IRQ-work storage, then triggers normal software interrupt processing.
- Risks/study: queue-full paths intentionally collapse head to tail and log overflow; device-mondo path handles negative IVEC values as encoded VIRQ cookies rather than table indexes.
