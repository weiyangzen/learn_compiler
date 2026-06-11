# Research: sources/binutils-gdb/gdb/msp430-tdep.c

Source group: `group-000332-760403e3e742`
Grouped report: `Docs/researches/groups/group-000332-760403e3e742_research.md`

## `sources/binutils-gdb/gdb/msp430-tdep.c`
- Purpose: MSP430/MSP430X architecture support including pseudo-register handling, prologue analysis, unwind, calling convention, return-value ABI, trampoline handling, and `gdbarch` construction from ELF attributes.
- Important symbols/config: raw vs pseudo register numbering, `msp430_gdbarch_tdep` (`isa`, `code_model`, `elf_flags`), `msp430_analyze_prologue`, `msp430_return_value`, `msp430_push_dummy_call`, and `msp430_skip_trampoline_code`.
- Dependencies/integration: depends on ELF attribute tags (`OFBA_MSPABI_Tag_*`), opcode decoder `msp430_decode_opcode`, prologue-value analysis, pseudo-register callbacks, and DWARF register translation.
- Risks/study notes: the ABI split between small and large code models affects pointer width, frame layout, return-value packing, and trampoline decoding. `msp430_skip_prologue` analyzes from `pc` rather than `func_addr`, which may under-scan if called away from function entry.
- Study notes: raw registers are intentionally unnamed and exposed through pseudo registers, so many higher-level consumers should use pseudo regnums (`MSP430_PC_REGNUM` etc.), not raw indices.
