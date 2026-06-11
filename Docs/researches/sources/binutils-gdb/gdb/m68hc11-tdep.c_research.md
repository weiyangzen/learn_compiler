# Research: sources/binutils-gdb/gdb/m68hc11-tdep.c

Source group: `group-000327-8034c87e7a31`
Grouped report: `Docs/researches/groups/group-000327-8034c87e7a31_research.md`

## `sources/binutils-gdb/gdb/m68hc11-tdep.c`
- Purpose: full architecture support for Motorola 68HC11/68HC12, including soft-register modeling, prologue decoding, unwinding, dummy calls, return ABI, register display, and ELF-specific behavior.
- Important symbols: `m68gc11_gdbarch_tdep`, `m68hc11_initialize_register_info`, `m68hc11_pseudo_register_read`, `m68hc11_scan_prologue`, `m68hc11_frame_unwind_cache`, `m68hc11_push_dummy_call`, `m68hc11_return_value`, `m68hc11_elf_make_msymbol_special`, `m68hc11_gdbarch_init`.
- Register model: mixes hard CPU regs with GCC “soft registers” stored in memory and discovered via minimal symbols like `_.frame`, `_.tmp`, `_.dN`; 68HC12 may expose banked PC via `HARD_PAGE_REGNUM`.
- Prologue/unwind logic: table-driven instruction-sequence matcher (`insn_sequence`) recognizes save-frame/local-allocation patterns for both 68HC11 and 68HC12; unwind state depends on return style `RTS`/`RTC`/`RTI`.
- ABI behavior: first arg may go in `D`/`X`; structures and values larger than 4 bytes use struct-return convention; pseudo-PC handling for banked mode synthesizes 32-bit addresses from page + PC.
- Dependencies: `opcode/m68hc11.h`, `elf/m68hc11.h`, `elf-bfd.h`, DWARF unwinder, reggroups, minimal symbols, target memory access.
- Integration role: a single file initializes both `bfd_arch_m68hc11` and `bfd_arch_m68hc12`, selecting behavior from ELF flags and arch kind.
- Risks: `use_page_register` incorrectly returns `tdep->stack_correction` instead of `tdep->use_page_register`, which looks like a visible bug; global soft-register cache is process-wide mutable state; prologue analysis is compiler-pattern dependent.
- Study notes: this file couples symbol-table conventions, ELF flags, and unwind heuristics more tightly than most other targets; the soft-register mechanism is the main distinctive subsystem.
