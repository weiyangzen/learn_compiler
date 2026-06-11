# Research: sources/binutils-gdb/gdb/m68k-linux-tdep.c

Source group: `group-000327-8034c87e7a31`
Grouped report: `Docs/researches/groups/group-000327-8034c87e7a31_research.md`

## `sources/binutils-gdb/gdb/m68k-linux-tdep.c`
- Purpose: GNU/Linux OSABI layer for m68k, handling sigtramp unwinding, Linux core regsets, shared-library/TLS hooks, and uClinux differentiation.
- Important symbols: `m68k_linux_pc_in_sigtramp`, `m68k_linux_get_sigtramp_info`, `m68k_linux_sigtramp_frame_cache`, `m68k_linux_gregmap`, `m68k_linux_fpregmap`, `m68k_linux_iterate_over_regset_sections`, `m68k_linux_init_abi`, `target_is_uclinux`.
- Signal support: detects normal vs RT trampolines from opcode windows around PC; chooses among three saved-register layouts: classic Linux sigcontext, uClinux sigcontext, or RT `ucontext`.
- Core support: regsets are expressed with `regcache_map_entry` tables; `.reg` includes an explicit skip for `orig_d0`; `.reg2` covers 8 FP regs plus 3 control regs.
- Dependencies: `linux-tdep`, `glibc-tdep`, `solib-svr4-linux`, `observable`, `auxv`, `regset`, `trad-frame`, `m68k-tdep.h`.
- Integration role: extends base m68k architecture with Linux calling/return rules, sigtramp unwinder, shared-library resolver skipping, regset iteration, and TLS module-address fetch.
- Risks: sigtramp detection is raw-instruction matching; `target_is_uclinux` is global cached state reset only on inferior creation; frame ID comment notes known long-standing inaccuracy for trampoline start PC.
- Study notes: the uClinux split is the key Linux-specific wrinkle; this file is a good example of OSABI code layering on a reusable architecture core.
