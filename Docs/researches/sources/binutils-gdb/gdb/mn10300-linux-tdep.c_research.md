# Research: sources/binutils-gdb/gdb/mn10300-linux-tdep.c

Source group: `group-000332-760403e3e742`
Grouped report: `Docs/researches/groups/group-000332-760403e3e742_research.md`

## `sources/binutils-gdb/gdb/mn10300-linux-tdep.c`
- Purpose: GNU/Linux-specific MN10300/AM33 support for ELF core regsets and signal trampoline unwinding.
- Important symbols/config: ELF greg/fpreg typedefs, `am33_supply_*`/`am33_collect_*`, `am33_gregset`/`am33_fpregset`, trampoline descriptors `am33_linux_sigframe` and `am33_linux_rt_sigframe`, and `am33_linux_init_osabi`.
- Dependencies/integration: tied to Linux kernel gregset/fpregset numbering, `mn10300-tdep.h` register enums, `linux_init_abi`, and SVR4 shared-library handling.
- Risks/study notes: the `regnum == -1` recursion in `am33_supply_gregset_method`/`collect` iterates `0..MN10300_ELF_NGREG-1`, which matches raw indices rather than all visible GDB regnums and appears to omit higher-numbered cases like `E_MCVF_REGNUM`. Signal-frame unwinding is pure offset math from kernel comments, so any kernel struct drift would break it silently.
