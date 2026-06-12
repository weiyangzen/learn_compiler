# Research: sources/gcc/gcc/config/aarch64/aarch64.h

## Purpose
This header is the central target-description contract for GCC's AArch64 backend. It defines the architectural feature model, ABI- and data-layout policy, register-file description, calling-convention state, frame-layout structures, legality/cost macros for RTL expansion, and many target hooks that the rest of the AArch64 port consumes. In practice, it is the place where generic GCC middle-end interfaces are specialized into AArch64 behavior.

## Important APIs/Data Structures
`aarch64_get_asm_isa_flags`, `aarch64_get_isa_flags`, and the `aarch64_asm_isa_flags` / `aarch64_isa_flags` access macros provide the current feature bitmap from option state.

`enum class aarch64_feature` plus the generated `AARCH64_FL_*` constants encode ISA modes, architectural revisions, and extensions pulled from `.def` files. `AARCH64_HAVE_ISA(X)` is the main query macro used to derive capability booleans.

The `TARGET_*` macro family is the public feature surface for the backend. It derives higher-level availability rules such as `TARGET_SIMD`, `TARGET_SVE`, `TARGET_SME`, `TARGET_BF16_FP`, `TARGET_GCS`, and many combined streaming/non-streaming predicates.

Register modeling is defined by `FIXED_REGISTERS`, `CALL_REALLY_USED_REGISTERS`, `REGISTER_NAMES`, `ADDITIONAL_REGISTER_NAMES`, `GP_REGNUM_P`, `FP_REGNUM_P`, `PR_REGNUM_P`, and `enum reg_class`. These establish allocator-visible classes for GPRs, SIMD/FP registers, predicate registers, system registers, and fake internal registers.

`struct aarch64_frame` is the core frame-layout record. It stores save-slot offsets, saved register vectors, varargs area sizes, stack-adjustment stages, frame-chain decisions, SVE/SME-specific probe state, and shadow-call-stack state.

`machine_function` extends per-function backend state with an `aarch64_frame`, register wrapping flags, synthesized pseudo registers such as `tpidr2_block` and `za_save_buffer`, call-side state for PSTATE.SM changes, vector-load bookkeeping, SEH state, and the selected PCS.

`CUMULATIVE_ARGS` tracks AAPCS64 argument assignment state: current PCS variant, ISA mode, next core/vector/predicate argument registers, stack usage, silent/error behavior, and SME mode-switch save state.

The ABI and call interface are anchored by `enum arm_pcs`, `enum aarch64_abi_type`, `INIT_CUMULATIVE_ARGS`, `FUNCTION_ARG_REGNO_P`, `AARCH64_STRUCT_VALUE_REGNUM`, `EH_RETURN_DATA_REGNO`, `LIBCALL_VALUE`, and the various frame/debug register-number macros.

## Control Flow
The header itself does not execute runtime logic, but it defines the compile-time decision flow used by the backend.

Feature flow starts from option-derived ISA bitmaps, then moves through `AARCH64_HAVE_ISA`, and finally through composed `TARGET_*` predicates. These predicates gate instruction availability, streaming-mode semantics, SVE/SME combinations, erratum workarounds, and codegen choices elsewhere in the backend.

ABI/layout flow starts from target configuration macros such as endianness, word size, `TARGET_ILP32`, alignment constants, and type-size definitions. Those feed generic GCC layout code, argument lowering, and frame construction.

Register-allocation flow is established by the fixed/call-used tables, register names, class contents, elimination pairs, and helper predicates. Generic reload and IRA/LRA logic use these definitions to determine valid hard-register placements and frame-pointer elimination.

Call/frame flow is described by `CUMULATIVE_ARGS` initialization, PCS selection, `aarch64_frame` population, and hooks like `TARGET_COMPUTE_FRAME_LAYOUT`. Prologue/epilogue generation, unwind emission, and save/restore expansion depend on these declarations.

Addressing and expansion flow is constrained through macros such as `CONSTANT_ADDRESS_P`, `REGNO_OK_FOR_BASE_P`, `REGNO_OK_FOR_INDEX_P`, `MOVE_RATIO`, `CLEAR_RATIO`, `SET_RATIO`, `LOAD_EXTEND_OP`, `SELECT_CC_MODE`, `STACK_DYNAMIC_OFFSET`, and `BRANCH_COST`. These macros steer generic expansion and optimization passes toward AArch64-specific legality and cost models.

## Dependencies
The feature enumeration is generated from `aarch64-isa-modes.def`, `aarch64-option-extensions.def`, and `aarch64-arches.def`.

The options and tuning layer depends on `config/aarch64/aarch64-opts.h` and on many external backend symbols and functions declared here, such as `aarch64_layout_frame`, `aarch64_select_cc_mode`, `aarch64_init_cumulative_args`, `aarch64_adjust_reg_alloc_order`, and the option-rewrite helpers for `-march/-mcpu`.

Type and mode decisions depend on GCC core infrastructure like `global_options`, `machine_mode`, `poly_int`, `rtx`, `tree`, register numbers, and target hook macros supplied by the wider compiler.

The header also exposes backend-visible type nodes for `__mfp8`, `__fp16`, `__bf16`, and the Windows Arm64 `va_list`, which links it to builtin/type initialization code in the AArch64 frontend/backend bridge.

## Integration Points
Frontend integration happens through `TARGET_CPU_CPP_BUILTINS()` and `REGISTER_TARGET_PRAGMAS()`, which let the AArch64 port inject preprocessor builtins and pragmas.

Middle-end integration is extensive: storage layout macros, mode-promotion rules, address legality, move/set ratios, condition-code selection, profiling hooks, and unwind/data-format hooks all plug directly into GCC target interfaces.

Back-end integration includes prologue/epilogue generation, assembly output, debug/unwind register mapping, frame computation, TLS model selection, SVE vector-length handling, and mode-switch optimization for SME state.

ACLE and builtin headers integrate through the exported target feature macros and visible type nodes. Those headers rely on the backend to recognize `__fp16`, `__bf16`, SVE/SME state, and extension-specific builtins consistently with this file's feature model.

## Risks
The file is macro-dense and highly coupled to GCC internals. Small changes can silently alter code generation, calling convention behavior, register allocation, or unwind metadata across the whole AArch64 port.

Streaming/SME/SVE combined predicates are especially subtle. Macros like `TARGET_SVE`, `TARGET_SVE2`, and the `TARGET_SSVE_*` family intentionally blend architectural availability with PSTATE.SM state; an incorrect predicate can expose instructions in the wrong execution mode.

ABI-sensitive constants such as alignments, `LONG_TYPE_SIZE`, `POINTER_SIZE`, DWARF register numbers, or `AARCH64_STRUCT_VALUE_REGNUM` are high-risk because they affect interoperability with assemblers, debuggers, libc, and external binaries.

`aarch64_frame` and `CUMULATIVE_ARGS` carry complicated invariants for varargs, SVE/SME save state, and frame probing. Layout mistakes here would likely surface as wrong-code, unwinding failures, or hard-to-debug stack corruption.

## Test/Build Signals
Build-time signals come from the amount of GCC machinery this header feeds: failures would likely appear in AArch64 backend compilation, generated insn code, or any user of target macros and declarations.

Meaningful regression signals would include AArch64 bootstrap/build success, ACLE builtin compilation, ABI/calling-convention tests, prologue/epilogue and unwind tests, SVE/SME mode-switch coverage, and option-rewrite tests for `-march/-mcpu/-mtune`.

Because many decisions are macro-only, some regressions would not show up as compile errors. Assembly-diff tests, DejaGNU target tests, and runtime ABI/unwind validation are the important downstream signals for changes in this header.
