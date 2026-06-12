# Research: sources/gcc/gcc/config/epiphany/epiphany.cc

## Purpose
Implements the Epiphany backend proper: target hooks, calling convention rules, frame layout, operand/address printing, long-call decisions, mode-switching support for FP configuration, vectorization hooks, interrupt-function behavior, and custom pass registration.

## Important APIs/Data Structures
- Global target state: `epiphany_cpu_type`, `epiphany_mangle_cpu`, `epiphany_punct_chars`, `epiphany_normal_fp_rounding`.
- Per-function state via `machine_function_t` and `current_frame_info`.
- Target hook implementations wired through macros such as `TARGET_FUNCTION_ARG`, `TARGET_LEGITIMATE_ADDRESS_P`, `TARGET_MODE_*`, `TARGET_VECTORIZE_*`, and `TARGET_ASM_OUTPUT_MI_THUNK`.
- Core routines: `epiphany_compute_frame_size`, `epiphany_expand_prologue`, `epiphany_expand_epilogue`, `epiphany_function_arg`, `epiphany_legitimate_address_p`, `emit_set_fp_mode`, `epiphany_expand_set_fp_mode`, `epiphany_mode_needed`, `epiphany_mode_after`, `epiphany_start_function`.

## Control Flow
1. `epiphany_init` runs during target initialization, builds register tables, configures punctuation, computes normal FP rounding, and inserts extra RTL passes (`mode_switch_use`, cloned mode-switch passes, resolve pass, extra peephole2).
2. During function compilation, `epiphany_init_machine_status` resets per-function state and `epiphany_compute_function_type` classifies interrupt handlers.
3. Calling-convention hooks assign arguments and return values; address and operand hooks constrain RTL legality and final assembly syntax.
4. Prologue/epilogue generation computes frame size, saves/restores registers, handles interrupt state (`STATUS`, `IRET`), and emits specialized stack-adjust patterns.
5. FP mode-switch entities model CONFIG/FPU state through `epiphany_mode_needed`, `emit_set_fp_mode`, `epiphany_expand_set_fp_mode`, and `epiphany_insert_mode_switch_use`.
6. Final emission helpers handle thunks, function forwarders, long-call trampolines, and alignment-sensitive constants.

## Dependencies
- Pulls in broad GCC backend infrastructure: RTL, DF analysis, pass manager, target hooks, attribute/generated headers, varasm, calls, output, and builtins.
- Depends on mode definitions from `epiphany-modes.def`, declarations from `epiphany-protos.h`, and macros from `epiphany.h`.
- Cooperates with auxiliary passes in `mode-switch-use.cc` and `resolve-sw-modes.cc`.

## Integration Points
- Machine descriptions call many helpers directly through generated code.
- Driver/assembler output is affected through hook registration and `epiphany_start_function`.
- Vectorizer, scheduler, frame elimination, nested-function trampolines, and C++ thunk emission all flow through this file.
- Interrupt attributes and `forwarder_section` attributes alter both CFG assumptions and emitted text sections.

## Risks
- High complexity in frame layout and interrupt handling makes ABI regressions plausible.
- The mode-switch pipeline spans multiple passes and per-function counters; ordering bugs can silently mis-handle FP rounding or CONFIG saves.
- Addressing legality, post-modify handling, and vector misalignment support are tightly coupled to instruction patterns.
- Comments acknowledge historical fragility around peephole rescans and generated-header interactions.

## Test/Build Signals
- Strong signals come from Epiphany bootstrap and execution of backend regression suites covering varargs, interrupt handlers, nested functions, long calls, vector codegen, and FP rounding.
- Build-time indicators include successful registration of custom passes and clean compilation against generated attribute/config headers.
- Any failure in prologue unwind notes, function forwarders, or mode-switch dataflow is likely to surface in RTL expansion or target-specific torture tests.
