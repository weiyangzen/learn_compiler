# Research: sources/binutils-gdb/gdb/mn10300-tdep.c

Source group: `group-000332-760403e3e742`
Grouped report: `Docs/researches/groups/group-000332-760403e3e742_research.md`

## `sources/binutils-gdb/gdb/mn10300-tdep.c`
- Purpose: core MN10300/AM33 architecture support: register naming/types, return-value ABI, prologue analysis, unwinding, dummy calls, DWARF register mapping, and `gdbarch` construction.
- Important symbols/config: `mn10300_prologue`, `mn10300_type_align`, `mn10300_return_value`, the large `mn10300_analyze_prologue` decoder, `mn10300_push_dummy_call`, `mn10300_dwarf2_reg_to_regnum`, and `mn10300_gdbarch_init`.
- Dependencies/integration: uses prologue-value analysis (`pv_t`, `pv_area`), target memory reads, DWARF unwinders, `gdbarch_init_osabi`, and `mn10300_gdbarch_tdep.am33_mode` from the header to specialize decoding.
- Risks/study notes: the prologue analyzer is instruction-decoder heavy and architecture-fragile; unsupported opcodes stop analysis early. There is a visible likely bug in the `add imm32, aN` path: it reads 4 bytes into `buf` but calls `extract_signed_integer (buf, 2, ...)`, which would truncate the immediate and miscompute frame state.
- Study notes: dummy-call setup explicitly compensates for GCC `-mrelax` call-site stack adjustments by probing unwind info after building a synthetic frame; that is a key ABI nuance in this port.
