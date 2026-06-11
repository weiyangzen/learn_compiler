# Research: sources/binutils-gdb/gdb/frv-linux-tdep.c

Source group: `group-000307-e21aaf48127f`
Grouped report: `Docs/researches/groups/group-000307-e21aaf48127f_research.md`

## `sources/binutils-gdb/gdb/frv-linux-tdep.c`
- Purpose: FR-V GNU/Linux target support for signal trampolines, core-file regsets, and OSABI registration.
- Key symbols: `frv_linux_pc_in_sigtramp`, `frv_linux_sigcontext_reg_addr`, sigtramp `frame_unwind_legacy`, greg/fpreg regset maps, `frv_linux_supply_gregset`, `frv_linux_iterate_over_regset_sections`, `frv_linux_init_abi`, `frv_linux_elf_osabi_sniffer`.
- Dependencies: FR-V register numbering/types, Linux ABI helpers, traditional frame cache, ELF headers/flags, regset infrastructure, frame unwinder registration.
- Integration role: supplies FR-V-specific unwinding for Linux signal frames and teaches GDB how to map FR-V Linux core-file note sections into the register cache.
- Risks: sigtramp decoding depends on exact instruction patterns and hardcoded kernel-structure offsets derived from historical kernel headers; comments note the sigtramp frame ID currently uses current PC instead of trampoline start, which is acknowledged broken.
- Study note: the gregset intentionally includes FDPIC loadmap addresses beyond the kernel’s nominal `ELF_NGREG`, matching BFD’s prstatus extraction behavior.
