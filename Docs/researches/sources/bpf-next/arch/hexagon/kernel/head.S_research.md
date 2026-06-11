# Research: sources/bpf-next/arch/hexagon/kernel/head.S

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/hexagon/kernel/head.S`
Purpose: early boot entry and initial page-table handoff to the VM. Key items: computes physical `swapper_pg_dir`, patches identity and kernel `PAGE_OFFSET` mappings in 4MB chunks, calls `__vmnewmap`, jumps into virtual space, tears down VA=PA aliases, installs provisional vectors, sets up the init task stack and `THREADINFO_REG`, zeros `.bss`, optionally stores `__phys_offset`, and calls `start_kernel`; also reserves `external_cmdline_buffer` as one page. Dependencies/integration: depends on VM trap wrappers, segment-table symbols, thread-info layout, and linker symbols like `_end`/`__bss_start`. Risks/study: boot correctness is tightly coupled to MMU bit constants and VM behavior; comments mark several fragile assumptions.
