# Research: sources/gcc/gcc/config/sh/sh.h

## Purpose
This is the master target description header for GCC's SH backend. It centralizes default CPU selection, ABI/layout policy, register naming and classes, assembler/linker specs, PIC handling, calling convention details, EH encoding rules, and backend-specific pragma/phase hooks.

## Important APIs/Data Structures
- Target-selection macros such as `TARGET_SH2A`, `TARGET_FPU_ANY`, `TARGET_DYNSHIFT`, `TARGET_DEFAULT`, and `MASK_ARCH`.
- Driver/spec interfaces including `CPP_SPEC`, `ASM_SPEC`, `LINK_SPEC`, `DRIVER_SELF_SPECS`, `EXTRA_SPECS`, and the `SUBTARGET_*` override family.
- Backend enums and state: `sh_divide_strategy_e`, `sh_atomic_model`, `processor_type`, `mdep_reorg_phase_e`, plus globals like `sh_div_strategy`, `sh_cpu`, and `mdep_reorg_phase`.
- Register and ABI definitions: `REGISTER_NAMES`, `DEBUGGER_REGNO`, `FUNCTION_ARG_REGNO_P`, `EH_RETURN_DATA_REGNO`, and layout macros such as `POINTER_SIZE`, `BIGGEST_ALIGNMENT`, and `Pmode`.

## Control Flow
Preprocessor selection happens first: default architecture, endianness, multilib defaults, and subtarget specs compose the command-line behavior seen by GCC, `cc1`, `as`, and `ld`. During compilation, the header's register classes, mode/layout rules, addressing predicates, and assembler output hooks steer RTL expansion, reload, scheduling, and final emission. Later passes also consult SH-specific phase state such as `mdep_reorg_phase` and EH/pic macros during reorg and object generation.

## Dependencies
It depends on generic GCC target infrastructure and on SH backend implementation files that provide functions referenced by macros, such as reload legalization, branch costing, loop alignment, pragma handlers, and assembler emit helpers. It also includes `config/vxworks-dummy.h` so VxWorks-related override points exist even when that OS layer is absent.

## Integration Points
Every SH backend source that includes `tm.h` effectively consumes this file. OS/vendor overlays like `superh.h` and `vxworks.h` override its `SUBTARGET_*` hooks, while passes such as `sh_treg_combine` and `sh_optimize_sett_clrt` rely on the condition-code and register conventions defined here.

## Risks
The file is macro-dense and policy-heavy, so small edits can change code generation globally. Several behaviors are selected indirectly through spec strings, which makes misconfiguration easy to miss until driver or linker invocations fail. It also carries long-lived compatibility constraints, such as SH2A endianness checks and specialized atomic/divide strategies, that can regress obscure toolchain combinations.

## Test/Build Signals
Successful SH target builds require this header to parse cleanly across compiler, assembler, and driver contexts. Regressions typically surface through multilib selection, macro builtin tests, assembler/linker command diffs, ABI-sensitive codegen tests, and SH backend execution tests that exercise PIC, EH, delay-slot, and calling-convention paths.
