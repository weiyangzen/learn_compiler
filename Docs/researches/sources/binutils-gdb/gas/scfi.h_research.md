# Research: sources/binutils-gdb/gas/scfi.h

Source group: `group-000212-04154dd0147c`
Grouped report: `Docs/researches/groups/group-000212-04154dd0147c_research.md`

## `sources/binutils-gdb/gas/scfi.h`
- Purpose: public interface for SCFI synthesis and emission.
- Important symbols: `scfi_ops_cleanup`, `scfi_op_add_cfi_label`, `scfi_op_add_signal_frame`, `scfi_emit_dw2cfi`, `scfi_synthesize_dw2cfi`.
- Dependencies: includes `as.h` and `ginsn.h`; exposes `ginsnS`, `symbolS`, `gcfgS`, `gbbS`.
- Integration role: separates SCFI internals from callers that only need to add special ops or trigger synthesis/emission.
- Risks: header exposes `scfi_opS`-typed cleanup without defining the struct here, so type visibility depends on broader GAS headers.
- Study notes: comments clarify that some SCFI ops are parser-inserted rather than synthesized.
