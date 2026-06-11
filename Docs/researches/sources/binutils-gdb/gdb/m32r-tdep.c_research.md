# Research: sources/binutils-gdb/gdb/m32r-tdep.c

Source group: `group-000327-8034c87e7a31`
Grouped report: `Docs/researches/groups/group-000327-8034c87e7a31_research.md`

## `sources/binutils-gdb/gdb/m32r-tdep.c`
- Purpose: core M32R architecture support: registers, breakpoint encoding, calling convention, prologue analysis, frame unwinding, and gdbarch initialization.
- Important symbols: `m32r_memory_insert_breakpoint`, `m32r_memory_remove_breakpoint`, `m32r_breakpoint_kind_from_pc`, `m32r_sw_breakpoint_from_kind`, `decode_prologue`, `m32r_skip_prologue`, `m32r_frame_unwind_cache`, `m32r_push_dummy_call`, `m32r_return_value`, `m32r_gdbarch_init`.
- Breakpoints: special handling for M32R little-endian instruction packing in 32-bit fetch units; breakpoint insertion may modify only part of a 32-bit word and preserve/clear the parallel bit.
- Unwinding: prologue scanner infers frame size and saved registers from 16-bit and 32-bit instruction encodings; LR is treated as caller PC when building previous-frame register mapping.
- Calling/return ABI: args start in `r0-r3`; large structs/unions are passed by reference; return values up to 8 bytes come back in `RET1/RET2`.
- Dependencies: `regcache`, frame APIs, disassembly/memory readers, `m32r-tdep.h`, `gdbarch`, `arch-utils`.
- Integration role: establishes the base M32R `gdbarch`, then lets OSABI code override pieces via `gdbarch_init_osabi`.
- Risks: prologue decoding is heuristic and instruction-pattern specific; some comments note uncertainty when no `mv fp, sp` is found; dummy call code increments/decrements `argreg` and sizes in a way worth careful review when debugging ABI issues.
- Study notes: this is the architectural anchor; Linux files mostly adapt its register numbering and unwind model.
