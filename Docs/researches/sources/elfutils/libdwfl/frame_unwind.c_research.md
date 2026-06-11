# Research: sources/elfutils/libdwfl/frame_unwind.c

Source group: `group-004713-abaacb9cd237`
Grouped report: `Docs/researches/groups/group-004713-abaacb9cd237_research.md`

## `sources/elfutils/libdwfl/frame_unwind.c`
- Purpose: compute caller frames from a `Dwfl_Frame` using DWARF CFI first and machine backend unwinding (`ebl_unwind`) as fallback.
- Important symbols/config: `__libdwfl_frame_unwind`, `handle_cfi`, `expr_eval`, `__libdwfl_frame_reg_get`, `__libdwfl_frame_reg_set`, `DWARF_EXPR_STACK_MAX`, `DWARF_EXPR_STEPS_MAX`, `DWFL_UNWOUND_*`.
- Dependencies: libdw CFI APIs (`dwarf_cfi_addrframe`, `dwarf_frame_register`, `dwarf_frame_cfa`), `Ebl` register mapping/backends, process `memory_read` callback.
- Integration role: core of libdwfl thread stack walking; fills `Dwfl_Frame.unwound`, register file, PC state, signal-frame flag, and unwind source metadata.
- Risks/study notes: DWARF expression support is intentionally partial and defensive; invalid bytecode often degrades to “register unset” instead of aborting unwind; special arch handling exists for SPARC RA offset, PPC duplicate RA numbering, and AArch64 PAC stripping.
