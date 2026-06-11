# Research: sources/binutils-gdb/gdb/amd64-tdep.c

Source group: `group-000278-125ffdc19d02`
Grouped report: `Docs/researches/groups/group-000278-125ffdc19d02_research.md`

## `sources/binutils-gdb/gdb/amd64-tdep.c`
Purpose: Core architecture support for AMD64 in GDB. It defines register naming/numbering, DWARF mappings, pseudo-register behavior, SysV ABI argument/return classification, dummy calls, prologue/epilogue analysis, stack unwinding, displaced stepping/instruction relocation, floating-point/xsave marshaling, longjmp target lookup, SystemTap syntax hooks, and optional x32 ABI adjustments.

Important symbols/configuration:
- Register metadata: `amd64_register_names`, AVX/AVX512/ZMM/K/PKRU name tables, `amd64_dwarf_regmap`, and `amd64_arch_regmap`.
- Pseudo-register handlers: `amd64_pseudo_register_name`, `amd64_pseudo_register_read_value`, `amd64_pseudo_register_write`, and `amd64_ax_pseudo_register_collect`.
- ABI classification: `enum amd64_reg_class`, `amd64_classify*`, `amd64_return_value`, `amd64_push_arguments`, and `amd64_push_dummy_call` implement SysV AMD64 calling rules, including aggregate classification and x87/SSE cases.
- Displaced stepping: `amd64_insn`, opcode tables, prefix parsing, RIP-relative rewrite via `fixup_riprel`, instruction relocation, call/jump/syscall classification, and `amd64_displaced_step_fixup`.
- Unwinding/prologue logic: `amd64_analyze_*`, `amd64_frame_cache`, signal-trampoline unwinder, epilogue unwinders, and `amd64_skip_prologue`.
- FP/XSTATE handling: `amd64_fpregset`, `amd64_supply_fxsave/xsave`, `amd64_collect_fxsave/xsave`.
- ABI initialization: `amd64_init_abi`, `amd64_x32_init_abi`, and `amd64_target_description`.
- Self-tests validate instruction decoding and RIP-relative/VEX/EVEX fixups.

Dependencies/integration:
- This is the architecture base that OSABI files extend.
- Relies heavily on `i386_gdbarch_tdep`, i387 helpers, x86 xstate/target-description code, frame infrastructure, symbol/line tables, and SystemTap support.
- Registers both generic AMD64 and generic x32 “no OSABI” handlers in `INIT_GDB_FILE`.

Risks:
- Prologue analysis is heuristic and compiler-pattern driven; unusual codegen can degrade unwinding.
- Displaced stepping logic must correctly parse many prefix families; bugs here can corrupt execution when single-stepping relocated instructions.
- Aggregate ABI classification is subtle, especially for packed/unaligned/C++ types.
- Several behaviors intentionally trust producer metadata or line tables, which can vary by compiler quality.

Study notes:
- This is the architectural center of the subset; read it before the OS-specific tdep files.
- The main conceptual clusters are: register model, SysV calling convention, unwind/prologue analysis, and displaced instruction execution.
- `amd64_x32_init_abi` shows that x32 is layered on the same machine model with narrower `long`/pointer types and different pseudo-register typing.
