# Research: sources/binutils-gdb/gdb/i386-netbsd-tdep.c

Source group: `group-000317-e4a599ae1f8a`
Grouped report: `Docs/researches/groups/group-000317-e4a599ae1f8a_research.md`

## `sources/binutils-gdb/gdb/i386-netbsd-tdep.c`
- Purpose: NetBSD/i386 ABI description including register layouts and several sigtramp variants across ABI versions.
- Important symbols: register offset tables `i386nbsd_r_reg_offset`, `i386nbsd_sc_reg_offset`, `i386nbsd_mc_reg_offset`; multiple `tramp_frame` signatures (`sc16`, `sc2`, `si2`, `si31`, `si4`); `i386nbsd_sigtramp_cache_init`; `i386nbsd_init_abi`; `i386nbsdelf_init_abi`.
- Dependencies: trampoline/trad-frame infrastructure, generic i386/i387 ABI, NetBSD ABI helpers, SVR4 solib support.
- Integration role: registers NetBSD ELF OSABI support, installs multiple signal trampoline unwinders, and configures NetBSD-specific gregset plus struct-return behavior.
- Risks: many literal trampoline byte sequences and fixed `ucontext`/`mcontext` offsets make this version-sensitive; floating-point state is not handled in the trampoline cache setup.
- Study notes: NetBSD chooses explicit `tramp_frame_prepend_unwinder` patterns instead of callback-style sigtramp sniffers, making supported kernel/libc variants visible in one place.
