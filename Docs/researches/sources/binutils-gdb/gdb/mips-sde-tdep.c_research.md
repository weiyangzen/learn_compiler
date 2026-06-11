# Research: sources/binutils-gdb/gdb/mips-sde-tdep.c

Source group: `group-000331-9266fdea9766`
Grouped report: `Docs/researches/groups/group-000331-9266fdea9766_research.md`

## `sources/binutils-gdb/gdb/mips-sde-tdep.c`
- Purpose: MIPS SDE-specific OSABI detection and frame unwinding for exception/signal trampoline frames.
- Important symbols: `mips_sde_frame_cache` reconstructs saved registers from an `xcptcontext` placed at an ABI-dependent offset from SP; `mips_sde_frame_unwind` and `mips_sde_frame_base` plug this into GDB’s unwinder/frame-base stacks; `mips_sde_elf_osabi_sniffer` identifies SDE binaries by `.sde*` sections when generic ELF OSABI sniffing is inconclusive.
- Unwinding model: recognizes only functions named `_xcptcall` or `_sigtramp`; maps CP0 status/cause/EPC/badvaddr, GPRs, and HI/LO from the saved exception frame; frame ID uses `(start_addr, stack_addr)`.
- ABI sensitivity: stack offset to `xcptcontext` differs for `MIPS_ABI_O32` vs `N32/N64`; comments note the N32/N64 path is effectively a “wild guess”.
- Dependencies: frame/unwind APIs, symbol lookup via `find_pc_partial_function`, ELF metadata via `elf-bfd.h`, and generic MIPS ABI helpers.
- Risks: sniffer is symbol-name based rather than instruction/layout based; the N32/N64 exception-frame offset guess is fragile; no FP/DSP state is restored here even though SDE may save more context.
- Study notes: this file is narrowly scoped and not a general OS ABI layer; it exists to make SDE exception frames unwindable once an SDE binary has been identified.
