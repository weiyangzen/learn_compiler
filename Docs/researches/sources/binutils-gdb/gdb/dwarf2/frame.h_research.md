# Research: sources/binutils-gdb/gdb/dwarf2/frame.h

Source group: `group-000298-7fb4471b2dcb`
Grouped report: `Docs/researches/groups/group-000298-7fb4471b2dcb_research.md`

## `sources/binutils-gdb/gdb/dwarf2/frame.h`
- Purpose: public DWARF CFI frame-unwinding interface for GDB, defining register recovery rules, CFA description state, and architecture hooks for DWARF-based unwinder setup.
- Important symbols:
  - `enum dwarf2_frame_reg_rule`: encodes how a previous-frame register value is recovered (`SAVED_OFFSET`, `SAVED_REG`, `SAVED_EXP`, `SAME_VALUE`, GDB-internal `RA`, `CFA`, etc.).
  - `fn_prev_register`: callback type for custom previous-register computation.
  - `dwarf2_frame_state_reg`: per-register rule plus payload union (`offset`, `reg`, expression slice, or callback).
  - `dwarf2_frame_state_reg_info`: owns the dynamic register-rule table, CFA description (`cfa_reg`, `cfa_offset`, `cfa_exp`, `cfa_how`), and `prev` chain for `DW_CFA_remember_state`.
  - `dwarf2_frame_state`: live unwind state derived from a CIE/FDE, including producer quirks for ARM CFI interpretation.
  - Arch hooks: `dwarf2_frame_set_init_reg`, `dwarf2_frame_set_signal_frame_p`, `dwarf2_frame_set_adjust_regnum`, `dwarf2_append_unwinders`.
- Dependencies: `gdbarch`, frame APIs, `gdb::array_view`, DWARF per-CU data, and CIE/frame-base abstractions. Compile-time behavior pivots on `DWARF_FORMAT_AVAILABLE`.
- Integration role: this is the seam between DWARF CFI decoding and the generic frame-unwinder stack. Architectures install policy via hook setters; consumers call `dwarf2_frame_cfa`, `dwarf2_fetch_cfa_info`, and frame-base sniffers.
- Risks:
  - `dwarf2_frame_state_reg_info` copy constructor shallow-copies `prev`, while destructor deletes it; unless copies are tightly controlled elsewhere, ownership is non-obvious and potentially fragile.
  - The no-DWARF inline fallback for `dwarf2_fetch_cfa_info` has a visibly different signature shape than the DWARF-enabled declaration, suggesting compatibility debt in the disabled build path.
- Study notes: distinguish `UNSPECIFIED` vs `UNDEFINED`; the comments explicitly tie past GCC CFI issues to that semantic blur. The `memset(0)` assumption makes enum zero value significant.
