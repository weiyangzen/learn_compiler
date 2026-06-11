# Research: sources/binutils-gdb/gdb/i386-tdep.h

Source group: `group-000319-ddac29364462`
Grouped report: `Docs/researches/groups/group-000319-ddac29364462_research.md`

## `sources/binutils-gdb/gdb/i386-tdep.h`
- Purpose: central i386/x86-64 target-definition header for GDB, defining register numbering, ABI knobs, XSAVE/XSTATE metadata, and the exported hooks that `i386-tdep.c` and OS/ABI-specific files plug into.
- Important symbols/configuration: `enum struct_return`; `struct i386_gdbarch_tdep`; `enum i386_regnum`; `enum record_i386_regnum`; `I386_NUM_GREGS`, `I386_NUM_XREGS`, `I386_MAX_REGISTER_SIZE`; selector and max-instruction-length macros.
- `i386_gdbarch_tdep` is the key per-architecture state holder: greg/fpreg set sizing and offsets, optional register families (`st0`, `mm0`, `ymm0`, `k0`, `zmm0`, `pkru`, `ssp`, `fsbase`), XSAVE support (`xcr0`, `xsave_xcr0_offset`, `xsave_layout`), register-name tables, sigtramp metadata, pseudo-register types, core-note/TLS flags, process-record callbacks, and regset pointers.
- Dependencies visible here: `gdbarch.h`, `infrun.h`, `expression.h`, `gdbsupport/x86-xstate.h`, plus forward references to `frame_info_ptr`, `regcache`, `regset`, `target_desc`, `type`, `agent_expr`.
- Integration role: this header is the contract used by Windows/BSD/SVR4/ELF initializers, regset suppliers, displaced stepping, process record/replay, pseudo-register access, SystemTap parsing, and target-description selection.
- Risks: register numbering is ABI-sensitive and intentionally preserves deprecated MPX slots for compatibility with older gdbservers; many fields rely on sentinel `-1`/`0` values, so incomplete initialization can silently disable register families; deprecated `sc_pc_offset`/`sc_sp_offset` remain present and can diverge from `sc_reg_offset`.
- Study notes: read this as the index for all x86 target work in GDB. The main conceptual split is raw architectural storage versus pseudo-register exposure, with XSAVE/XSTATE support layered on top of base x87/SSE numbering.
