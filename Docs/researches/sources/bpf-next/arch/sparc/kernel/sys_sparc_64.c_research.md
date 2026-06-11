# Research: sources/bpf-next/arch/sparc/kernel/sys_sparc_64.c

Source group: `group-000892-c894720ca38c`
Grouped report: `Docs/researches/groups/group-000892-c894720ca38c_research.md`

## `sources/bpf-next/arch/sparc/kernel/sys_sparc_64.c`
- Purpose: native sparc64 syscall/mmap ABI layer, including 32-bit-layout handling, SysV IPC multiplexing, timing syscalls with SPARC-specific `timex` packing, `utrap_install`, and trap-driven helpers.
- Important symbols: `invalid_64bit_range()`, `arch_get_unmapped_area[_topdown]()`, `get_fb_unmapped_area()`, `arch_pick_mmap_layout()`, `sys_sparc_ipc`, `sys_sparc64_personality`, `sys_64_munmap`, `sys_64_mremap`, `sys_utrap_install`, `sys_memory_ordering`, `sys_kern_features`.
- Dependencies: thread flags (`TIF_32BIT`), VA-hole constants, generic IPC/syscall helpers, context tracking for breakpoints, and per-thread `utraps` storage.
- Integration role: owns the 64-bit address-space policy and several SPARC-only syscalls referenced from `syscall.tbl`.
- Risks/study: VA exclusion logic is central to correctness on 64-bit tasks; `utrap_install` does copy-on-write-like duplication of the handler table when shared count `utraps[0] > 1`, so that array layout is ABI-internal but semantically important.
