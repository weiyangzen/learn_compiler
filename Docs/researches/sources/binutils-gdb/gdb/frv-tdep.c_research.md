# Research: sources/binutils-gdb/gdb/frv-tdep.c

Source group: `group-000308-9a83e6627b30`
Grouped report: `Docs/researches/groups/group-000308-9a83e6627b30_research.md`

## `sources/binutils-gdb/gdb/frv-tdep.c`
- Purpose: FR-V target backend for GDB. It defines register layout, ABI/variant selection, pseudo-register handling, prologue analysis, frame unwinding, breakpoint rules, inferior call setup, return-value conventions, FDPIC function-pointer handling, and final `gdbarch` registration.
- Important symbols/configuration: `frv_gdbarch_tdep` stores ABI, GPR/FPR counts, hw watch/breakpoint counts, and register-name table. `new_variant`, `set_variant_num_gprs`, `set_variant_num_fprs`, `set_variant_abi_fdpic`, and `set_variant_scratch_registers` build per-machine variants. `frv_register_sim_regno` maps GDB regnums to simulator regnums. `frv_break_insn` and `frv_adjust_breakpoint_address` encode FR-V breakpoint semantics for packed VLIW bundles.
- Dependencies: heavy on GDB frame/regcache/gdbarch APIs, FR-V simulator constants (`sim-regno.h`, `sim/sim-frv.h`), ELF FR-V flags (`elf/frv.h`), FDPIC helpers declared in `frv-tdep.h`, and solib/TLS hooks via `solib-frv.h`.
- Integration role: `frv_gdbarch_init` selects machine-specific register counts from `bfd_arch_info->mach`, reads ELF flags for FDPIC/FR450 scratch-register features, wires frame unwinder/base, breakpoint ops, pseudo-register access, return-value logic, dummy-call support, FDPIC function-pointer conversion, solib ops, and TLS load-module lookup. `INIT_GDB_FILE` registers the backend for `bfd_arch_frv`.
- Risks: prologue parsing is handwritten around many instruction bitmasks and comments; it is brittle against compiler/codegen changes and intentionally heuristic when SAL info is missing. Several paths depend on exact register numbering and raw packet layout. Some simulator mappings explicitly leave ACC/ACCG unsupported (`FIXME`), so simulator integration is partial.
- Study notes: the unwind path centers on `frv_analyze_prologue` + `frv_unwind_cache`; inferior calling centers on `frv_push_dummy_call`; FDPIC-specific behavior is split across loadmap access, function-descriptor synthesis, and GOT setup.
