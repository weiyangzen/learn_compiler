# Research: sources/gcc/gcc/config/arm/arm.h

## Purpose
`arm.h` is the main ARM target configuration header for GCC. It defines target-visible macros, declares backend state, describes architecture and ABI feature switches, and binds frontend/driver hooks to ARM-specific code generation behavior.

## Important APIs/Data Structures
- `TARGET_CPU_CPP_BUILTINS()` routes predefined macro emission through `arm_cpu_cpp_builtins`.
- `arm_cc` enumerates ARM condition codes and is paired with `arm_current_cc` plus `ARM_INVERSE_CONDITION_CODE`.
- `all_fpus[]` and `arm_fpu_attr` describe selectable FPU configurations.
- `enum base_architecture` and many `extern int arm_arch*` flags encode architecture revision and feature presence such as CRC, CMSE, BF16, CDE, Thumb variants, FP16, and MVE.
- `arm_stack_offsets` records per-function frame layout offsets.
- `machine_function` extends `cfun` with ARM-specific per-function state such as stack layout, Thumb CC tracking, PIC register usage, call stubs, and pointer-authentication state.
- `enum arm_pcs` and `CUMULATIVE_ARGS` track calling convention variants and argument allocation state.
- Feature macros such as `TARGET_NEON`, `TARGET_HAVE_MVE`, `TARGET_CDE`, `TARGET_FP16`, `TARGET_BF16_FP`, `TARGET_HAVE_FPCXT_CMSE`, and vector-mode predicates like `VALID_MVE_MODE` and `ARM_HAVE_V8HF_LDST` gate later backend decisions.
- `REGISTER_TARGET_PRAGMAS()` registers ARM-specific pragmas and EABI attribute handling.

## Control Flow
- The file starts by selecting a lightweight `MACHMODE` definition for generator builds and the full `machine_mode` path otherwise.
- Driver/spec integration is established through `CPP_SPEC`, `EXTRA_SPECS`, `ASM_CPU_SPEC`, `TARGET_MODE_SPEC_FUNCTIONS`, and optional `native` CPU detection hooks.
- Runtime target behavior is largely expressed as macro predicates that compose architecture flags, ABI choices, and ISA bitmaps in `arm_active_target.isa`.
- Register usage, mode validity, and ABI details are exposed as declarative tables/macros that later GCC passes consume.
- Assembly emission is steered through macros such as `ASM_APP_OFF`, `ASM_OUTPUT_REG_PUSH/POP`, `ARM_DECLARE_FUNCTION_NAME`, `FINAL_PRESCAN_INSN`, and switch-table alignment helpers.
- MVE-specific predication inspection flows through `MVE_VPT_PREDICABLE_INSN_P`, `MVE_VPT_PREDICATED_INSN_P`, and `MVE_VPT_UNPREDICATED_INSN_P`, which query instruction attributes after recognition.

## Dependencies
- Includes `insn-modes.h` outside generator builds, `config/vxworks-dummy.h`, and `config/arm/arm-opts.h`.
- References many backend symbols defined elsewhere, including `arm_cpu_cpp_builtins`, `arm_select_cc_mode`, `arm_rewrite_mcpu`, `arm_asm_auto_mfpu`, `arm_target_mode`, `thumb*_final_prescan_insn`, `arm_declare_function_name`, and target ISA bitmaps.
- Uses GCC core types and globals such as `tree`, `rtx`, `cfun`, `crtl`, `HARD_REG_SET`, and instruction attribute accessors.

## Integration Points
- Frontends consume this header via target hooks and CPP builtin registration.
- Driver/spec code uses the spec strings and spec helper declarations to canonicalize `-march`, `-mcpu`, `-mfpu`, and target mode options.
- ARM builtin headers and builtin definition files depend on feature constants here, including CDE immediate limits and BF16/MVE/CMSE capability macros.
- Register allocation, reload, prologue/epilogue generation, instruction scheduling, and final assembly output all rely on declarations and macros in this header.

## Risks
- The file is macro-dense and cross-coupled; changing one feature predicate can silently alter CPP macros, ABI, instruction availability, and vector mode legality at once.
- Some logic depends on exact ordering or recognition context, such as MVE predication helpers that call `recog_memoized` and attribute queries.
- The mixture of architecture flags, ISA bitmaps, and ABI booleans makes it easy to introduce inconsistent feature states.
- `machine_function` and register-use tables are ABI-critical; accidental layout or semantic changes can cause miscompiles rather than obvious build errors.

## Test/Build Signals
- This header is central enough that syntax or type issues would likely break broad ARM-target builds immediately.
- Regressions would surface through option parsing, target macro tests, ABI/calling-convention tests, prologue/epilogue tests, and ARM/Thumb/NEON/MVE code generation tests.
- MVE, CMSE, BF16, FP16, and CDE behavior each have explicit feature macros here, so targeted tests should verify both positive and negative availability conditions.
