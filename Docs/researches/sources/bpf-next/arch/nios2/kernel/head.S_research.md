# Research: sources/bpf-next/arch/nios2/kernel/head.S

Source group: `group-000799-3d49ea12aab2`
Grouped report: `Docs/researches/groups/group-000799-3d49ea12aab2_research.md`

## `sources/bpf-next/arch/nios2/kernel/head.S`
Purpose: earliest boot code, cache init, relocation-to-RAM, exception hooks, fast TLB miss handler, `.bss` clearing, and handoff to `start_kernel`. Important symbols are `_start`, `exception_handler_hook`, `fast_handler`, `_current_thread`, and `nios2_boot_init`; it depends on linker symbols and config cache sizes. Integration role: establishes executable runtime state before C code; risks: relocation logic assumes correct VMA/LMA relationship, and fast TLB handler is extremely layout-sensitive.
