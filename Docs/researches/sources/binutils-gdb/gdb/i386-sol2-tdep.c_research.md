# Research: sources/binutils-gdb/gdb/i386-sol2-tdep.c

Source group: `group-000317-e4a599ae1f8a`
Grouped report: `Docs/researches/groups/group-000317-e4a599ae1f8a_research.md`

## `sources/binutils-gdb/gdb/i386-sol2-tdep.c`
- Purpose: Solaris i386 ABI description for gregset layout, signal context discovery via `ucontext_t`, and Solaris OSABI sniffing.
- Important symbols: `i386_sol2_gregset_reg_offset`; `i386_sol2_mcontext_addr`; `i386_sol2_init_abi`; `i386_sol2_osabi_sniffer`.
- Dependencies: generic i386 SVR4 ABI, Solaris common tdep helpers, SVR4 shared-library support, BFD section sniffing for `.SUNW_version`.
- Integration role: registers Solaris ELF OSABI, configures Solaris-specific gregset/fpregset sizes, and points signal unwinding at the `mcontext_t` embedded in `ucontext_t`.
- Risks: fixed `ucontext_addr + 36` offset is ABI-sensitive; `sizeof_fpregset = 380` embeds Solaris emulator/Weitek padding assumptions.
- Study notes: Solaris reuses SVR4 patterns heavily; the main local deltas are register layout and signal-frame address calculation.
