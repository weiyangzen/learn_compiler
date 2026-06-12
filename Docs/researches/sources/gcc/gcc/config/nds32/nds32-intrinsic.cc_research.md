# Research: sources/gcc/gcc/config/nds32/nds32-intrinsic.cc

## Purpose
This file implements the NDS32 GCC backend's builtin-intrinsic layer. Its job is to register `__builtin_nds32_*` entry points, validate whether a requested builtin is legal for the configured ISA/extensions, and lower each call into backend RTL via generated `GEN_FCN` machine-description emitters.

## Important APIs/Data Structures
- `nds32_read_argument(tree exp, unsigned int index)`: expands a call argument from `tree` form to RTL.
- `nds32_legitimize_target(enum insn_code icode, rtx target)`: ensures the builtin result lands in a valid operand-0 destination for the selected instruction pattern.
- `nds32_legitimize_argument(enum insn_code icode, int opnum, rtx arg)`: coerces arguments into forms acceptable to an MD operand predicate, including scalar-to-`CONST_VECTOR` expansion for vector modes.
- `nds32_check_constant_argument(...)`: enforces immediate-operand requirements and emits frontend diagnostics on mismatch.
- Family expanders such as `nds32_expand_noarg_builtin`, `nds32_expand_unop_builtin`, `nds32_expand_binopimm_builtin`, `nds32_expand_builtin_load`, `nds32_expand_builtin_store`, `nds32_expand_cctl_builtin`, `nds32_expand_scw_builtin`, and `nds32_expand_priority_builtin`: shared lowering helpers for builtin shape categories.
- `struct builtin_description { enum insn_code icode; const char *name; enum nds32_builtins code; bool return_p; }`: table-driven mapping from builtin enum to machine pattern and return convention.
- Static builtin groups such as `bdesc_noarg`, `bdesc_1arg`, `bdesc_1argimm`, `bdesc_2arg`, `bdesc_2argimm`, `bdesc_3arg`, `bdesc_3argimm`, `bdesc_load`, `bdesc_store`, and `bdesc_cctl`: the main declarative registry of supported intrinsics.
- `static GTY(()) tree nds32_builtin_decls[NDS32_BUILTIN_COUNT]`: GC-tracked builtin declaration table returned through `nds32_builtin_decl_impl`.
- `nds32_init_builtins_impl()`: constructs the language-visible builtin declarations with `add_builtin_function` and `build_function_type_list`.
- `nds32_expand_builtin_impl(...)`: central dispatch hook used when GCC expands a builtin call.

## Control Flow
- Builtin expansion starts in `nds32_expand_builtin_impl`.
- The function extracts `DECL_MD_FUNCTION_CODE` from the callee declaration, then performs feature gating before any RTL emission.
- The first gate rejects DSP, FPU, load/store, performance, performance-v2, and string-extension builtins when the corresponding `TARGET_*` or `NDS32_EXT_*` capability is absent.
- Some builtins bypass the table machinery entirely and emit fixed RTL sequences directly, for example barriers, GIE enable/disable plus trailing `dsb`, pending software interrupt helpers, cache-control whole-cache operations, and `nop`.
- Special cases with bespoke lowering then branch to helpers:
  - `SCW` synthesizes an extra address-helper register because the instruction encoding requires an address pair.
  - `SET_INT_PRIORITY` requires both arguments to be immediate constants.
- All remaining builtins are resolved by scanning the shape-specific descriptor arrays. The first matching descriptor selects the shared expansion routine for that argument pattern.
- Shared expanders normalize targets and operands, validate immediates where required, call the generated MD constructor with `GEN_FCN(icode)`, and emit the instruction when a non-null pattern is returned.
- Initialization runs in `nds32_init_builtins_impl`, which populates `nds32_builtin_decls` using a macro family that encodes the required function signatures.

## Dependencies
- GCC middle-end and backend IR/types: `tree`, `rtx`, `machine_mode`, `insn_code`, `CALL_EXPR_ARG`, `expand_normal`, `emit_insn`, `emit_move_insn`, `convert_move`.
- Generated machine-description metadata: `insn_data`, operand predicates, operand modes, and `GEN_FCN`.
- NDS32 target feature macros such as `TARGET_FPU_SINGLE`, `TARGET_FPU_DOUBLE`, `TARGET_ISA_V3M`, `TARGET_EXT_PERF`, `TARGET_EXT_PERF2`, `TARGET_EXT_STRING`, and `NDS32_EXT_DSP_P`.
- GCC builtin-registration APIs: `add_builtin_function`, `build_function_type_list`, `BUILT_IN_MD`.
- Diagnostics: `error`.

## Integration Points
- This file is the bridge between frontend-visible `__builtin_nds32_*` names and NDS32 machine-description instruction patterns.
- It depends on the backend's builtin enum namespace (`NDS32_BUILTIN_*`) and on MD-generated instruction constructors like `gen_unspec_*`, `gen_cctl_*`, and other `CODE_FOR_*` patterns.
- The load/store, cache-control, and vector builtins integrate directly with NDS32-specific instruction definitions rather than generic optabs.
- `nds32_builtin_decl_impl` and `nds32_init_builtins_impl` are target hook style entry points that other backend setup code can call to expose the builtin catalog to the compiler frontend.

## Risks
- The dispatch path is table-driven but still uses linear scans across many descriptor arrays, which is simple but easy to desynchronize if builtin enums, names, and machine patterns drift.
- `nds32_legitimize_argument` contains nontrivial vector constant repacking logic with explicit endian handling; mistakes there would silently miscompile vector immediates.
- Some emitted diagnostics are feature-specific and runtime-gated in expansion, so invalid builtin use may survive parsing but fail late during RTL expansion.
- `nds32_expand_scw_builtin` reuses `target` as both an input and output operand in the generated pattern; backend operand expectations must stay aligned with that convention.
- A null `GEN_FCN` result causes graceful failure via `NULL_RTX`, but the caller context must be prepared for that or the builtin may degrade into confusing secondary errors.

## Test/Build Signals
- Strong internal consistency checks come from operand predicates in `insn_data`, `gcc_unreachable`, and explicit `error(...)` diagnostics for unsupported targets and invalid immediates.
- The file is tightly coupled to generated MD artifacts; build failures are likely if a builtin's `CODE_FOR_*` pattern disappears or its operand contract changes.
- There are no local self-tests here. Confidence depends on backend compilation, builtin-expansion tests, and target-specific execution/assembly checks elsewhere in GCC's test infrastructure.
