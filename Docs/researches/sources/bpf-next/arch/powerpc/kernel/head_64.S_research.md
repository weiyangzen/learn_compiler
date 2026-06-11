# Research: sources/bpf-next/arch/powerpc/kernel/head_64.S

Source group: `group-000820-3e1ef571f66d`
Grouped report: `Docs/researches/groups/group-000820-3e1ef571f66d_research.md`

## `sources/bpf-next/arch/powerpc/kernel/head_64.S`
Purpose: primary 64-bit PowerPC bootstrap for Book3S and Book3E, including first-256-byte real-mode stubs, secondary CPU hold/release, relocation/copying, MMU-off/MMU-on transitions, and eventual handoff to `start_kernel`. Important symbols are `__start`, `__secondary_hold`, `generic_secondary_smp_init`, `copy_and_flush`, `relative_toc`, `start_here_multiplatform`, and Book3E thread helpers like `book3e_start_thread`; build-time behavior depends on `CONFIG_RELOCATABLE`, `CONFIG_PPC_BOOK3S`, `CONFIG_PPC_BOOK3E_64`, `CONFIG_SMP`, and OF/OPAL paths. Integration spans fixed sections, exception-vector include files, PACA setup, early platform firmware entry, and secondary bring-up; risks are relocation semantics (`__run_at_load`), real-vs-virtual TOC correctness, per-platform entry assumptions, and extremely tight first-256B code size/ABI constraints.
