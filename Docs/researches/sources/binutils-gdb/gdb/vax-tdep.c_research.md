# Research: sources/binutils-gdb/gdb/vax-tdep.c

Source group: `group-000402-ecbd967ea8dc`
Grouped report: `Docs/researches/groups/group-000402-ecbd967ea8dc_research.md`

## `sources/binutils-gdb/gdb/vax-tdep.c`
- Purpose: generic VAX architecture backend: register naming/types, core-regset decoding, calling convention, return values, breakpoint encoding, prologue skipping, frame unwinding/base computation, and `gdbarch` initialization.
- Important symbols/configuration: `vax_register_name`, `vax_register_type`, `vax_gregset`, `vax_store_arguments`, `vax_push_dummy_call`, `vax_return_value`, `vax_break_insn`, `vax_skip_prologue`, `vax_frame_cache`, `vax_frame_unwind`, `vax_frame_base`, `vax_frame_num_args`, and `vax_gdbarch_init`.
- ABI behavior: arguments are stack-built and pointed to by `AP`; struct returns use `R1` for the destination pointer on calls and `R0` to return the address from callees; scalar return values use `R0` and optionally `R1`; breakpoint opcode is single byte `0x03`.
- Unwinding/frame logic: frame base is `FP`; saved-register locations are reconstructed from the saved mask/control word at `FP+4`; PC/FP/AP/PS are always materialized from fixed offsets; saved SP is synthesized from post-save-stack position plus low control bits.
- Dependencies/integration: depends on generic frame/regcache/value/gdbarch infrastructure and on `vax-tdep.h` register numbering; `INIT_GDB_FILE(vax_tdep)` registers the architecture, and `gdbarch_init_osabi` later lets OS-specific code like `vax-netbsd-tdep.c` specialize it.
- Risks: prologue skipping is opcode-pattern based and narrow; frame unwinding assumes documented CALLS/CALLG frame layouts; register type is always `builtin_int`, which is simple but may hide nuances for PS/PC semantics.
- Study notes: good entry points are `vax_push_dummy_call` for inferior function calls and `vax_frame_cache` for unwind semantics; cross-check `VAX_NUM_REGS` and register order against native/core register suppliers.
