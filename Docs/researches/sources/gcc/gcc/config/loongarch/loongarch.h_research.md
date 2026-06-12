# Research: sources/gcc/gcc/config/loongarch/loongarch.h

## Purpose
This header is the central target description for GCC's LoongArch backend. It defines target-wide macros for data layout, register files, ABI-visible calling conventions, stack/frame rules, assembler syntax, debug/unwind behavior, and cost heuristics. Rather than implementing algorithms directly, it configures GCC middle-end and RTL passes by binding generic hooks and policies to LoongArch-specific constants and backend helpers.

## Important APIs/Data Structures
- Preprocessor hook macros connect generic GCC subsystems to backend helpers, including `REGISTER_TARGET_PRAGMAS()`, `TARGET_CPU_CPP_BUILTINS()`, `DWARF_FRAME_REGNUM`, `EH_USES`, `CLASS_MAX_NREGS`, `RETURN_ADDR_RTX`, `INITIAL_ELIMINATION_OFFSET`, `EPILOGUE_USES`, `ASM_OUTPUT_EXTERNAL`, and `ASM_OUTPUT_ASCII`.
- Machine-mode and layout macros define ABI-visible sizes and alignment, such as `UNITS_PER_WORD`, `POINTER_SIZE`, `LONG_TYPE_SIZE`, `LA_LONG_DOUBLE_TYPE_SIZE`, `BIGGEST_ALIGNMENT`, `STACK_BOUNDARY`, `Pmode`, and `FUNCTION_MODE`.
- Register-bank definitions model 32 GPRs, 32 FPRs, 8 FCC registers, plus pseudo frame/arg registers via `FIRST_PSEUDO_REGISTER`, `GP_REG_*`, `FP_REG_*`, `FCC_REG_*`, `FIXED_REGISTERS`, `CALL_USED_REGISTERS`, `REG_CLASS_NAMES`, `REG_CLASS_CONTENTS`, and `REG_ALLOC_ORDER`.
- Immediate/address legality helpers encode instruction constraints for combine/reload/pattern matching, including `IMM12_OPERAND`, `LU12I_OPERAND`, `LU32I_OPERAND`, `LU52I_OPERAND`, `ADDU16I_OPERAND`, `DUAL_IMM12_OPERAND`, `CONSTANT_ADDRESS_P`, and offset predicates like `LARCH_12BIT_OFFSET_P`.
- ABI state for argument passing is captured by `CUMULATIVE_ARGS`, which tracks consumed GPR and FPR argument registers through `num_gprs` and `num_fprs`.
- Per-function backend state lives in `struct loongarch_frame_info` and `struct machine_function`. These track frame size, save masks, save-area offsets, frame/arg pointer offsets, varargs spill area, next FCC allocation, and per-register wrapping state.

## Control Flow
This file drives control flow indirectly through GCC hook expansion. During option processing and preprocessing, macros route into `loongarch_register_pragmas` and `loongarch_cpu_cpp_builtins`. During RTL expansion and reload, register classification, mode promotion, immediate predicates, and address predicates determine which patterns are legal and which hard registers can satisfy them. During call lowering, `FUNCTION_ARG_REGNO_P`, `CUMULATIVE_ARGS`, return-register macros, and stack-elimination hooks define how arguments/results move between abstract call semantics and concrete LoongArch registers/stack slots. During prologue/epilogue generation and unwinding, frame structs plus hooks like `RETURN_ADDR_RTX`, `INITIAL_ELIMINATION_OFFSET`, `EPILOGUE_USES`, `DWARF_FRAME_REGNUM`, and `ASM_PREFERRED_EH_DATA_FORMAT` guide frame layout, CFA mapping, and exception metadata. During final assembly emission, label/output/comment macros and register-name tables decide the textual form sent to the assembler.

## Dependencies
- Includes `config/loongarch/loongarch-opts.h` and `config/loongarch/loongarch-evolution.h`, so option bits and ISA capability macros are expected to be defined elsewhere.
- Assumes broad GCC backend infrastructure: RTL constructors like `gen_rtx_REG`, tree/mode helpers like `TREE_CODE`, `TYPE_PRECISION`, `GET_MODE_SIZE`, `GET_MODE_CLASS`, and generic macros such as `IN_RANGE`, `ROUND_UP`, `HOST_WIDE_INT_*`, and `memory_address_p`.
- Relies on helper symbols implemented in `loongarch.cc` or related backend source, including `loongarch_dwarf_regno`, `loongarch_regno_to_class`, `loongarch_return_addr`, `loongarch_output_external`, `loongarch_output_ascii`, `loongarch_initial_elimination_offset`, `loongarch_class_max_nregs`, `loongarch_epilogue_uses`, and `loongarch_hard_regno_caller_save_mode`.
- Uses assembler/runtime conventions such as `_mcount`, `_flush_cache`, `.note.GNU-stack`, DWARF encodings, and the LoongArch `ibar` builtin.

## Integration Points
- GCC front end and driver integration: target pragmas, target CPU builtins, debug format defaults, and libgcc mode selection.
- Register allocator/reload integration: register classes, call-used/fixed maps, alloc order, base/index legality, and hard-register save mode selection.
- ABI/call-expansion integration: argument registers, return registers, varargs area accounting, outgoing-argument accumulation, stack boundaries, and struct-return policy.
- Vector ISA integration: `LSX_SUPPORTED_MODE_P`, `LASX_SUPPORTED_MODE_P`, register aliases `vr*` and `xr*`, and alignment macros that scale with LSX/LASX width.
- Assembler/debug/unwind integration: label rendering, external symbol emission, comment format, jump-table encoding, EH data format, DWARF register mapping, and stack-executability note emission.
- Runtime support integration: profiling via `_mcount`, trampoline cache flush via `_flush_cache`, and instruction-cache hazard clearing via `__builtin_loongarch_ibar`.

## Risks
- This file is macro-dense and globally influential; small changes can shift ABI, register allocation, unwind tables, or assembler syntax across the entire target.
- Several policies are conditional on target flags such as `TARGET_64BIT`, `TARGET_SOFT_FLOAT`, `TARGET_HARD_FLOAT_ABI`, `ISA_HAS_LSX`, and `ISA_HAS_LASX`; inconsistencies with option-definition code would cause silent miscompiles rather than obvious build errors.
- The same FP register file is aliased as scalar FP, LSX, and LASX registers. Any mismatch between supported modes and actual instruction constraints can surface as reload failures or illegal insns late in compilation.
- Hard-coded immediate predicates and alignment rules must match machine descriptions exactly. Divergence can produce invalid instruction selection or pessimized codegen.
- Comments note incomplete areas, such as `UNITS_PER_FP_REG` and `UNITS_PER_FP_ARG` being TODOs tied to `march`/`mabi`, indicating possible future ABI refinement or current simplification risk.

## Test/Build Signals
- The header exposes strong build-time signals through compile-time macro selection for 32-bit vs 64-bit mode, hard-float vs soft-float ABI, and LSX/LASX availability.
- Backend correctness would typically surface in GCC target tests that exercise argument passing, varargs, struct returns, unwind info, inline assembly register names, vector mode selection, and immediate/address constraints.
- Profiling, trampoline, and cache-management paths imply integration sensitivity with libgcc/runtime support objects and system assembler behavior.
- The presence of `IN_LIBGCC2` special casing for `TARGET_64BIT` indicates this header is used in both compiler proper and runtime-library builds, so regressions can break bootstrap or libgcc generation even before target test execution.
