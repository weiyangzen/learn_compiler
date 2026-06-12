# Research: sources/gcc/gcc/config/sh/sh-c.cc

## Purpose
This file implements SH-specific frontend hooks: pragma handlers that attach function attributes, and the target preprocessor builtin hook that advertises the selected SH CPU/FPU/ABI personality to source code.

## Important APIs/Data Structures
- `sh_add_function_attribute(const char *attr)` attaches an attribute to `current_function_decl` or defers it for the next function using `sh_deferred_function_attributes_tail`.
- Pragma handlers `sh_pr_interrupt`, `sh_pr_trapa`, and `sh_pr_nosave_low_regs` map directly to target attributes.
- `sh_cpu_cpp_builtins(cpp_reader *pfile)` defines macros such as `__sh__`, `__SH4A__`, `__SH_FPU_ANY__`, `__FDPIC__`, endianness markers, and the selected atomic-model macro.

## Control Flow
- Pragmas call a shared helper that either updates the current function declaration immediately or appends to the deferred-attribute list when no function is active yet.
- `sh_cpu_cpp_builtins` first defines generic SH identity macros, then switches on `sh_cpu` to emit processor-specific builtins, followed by FPU, vendor, FDPIC, endianness, and atomic-model macros.
- Several builtins depend on combinations of CPU and FPU flags, especially for SH2A, SH3E, SH4, and SH4A variants.

## Dependencies
- Includes GCC frontend and backend headers such as `c-common.h`, `attribs.h`, `tm_p.h`, and `stringpool.h`.
- Uses tree APIs like `get_identifier`, `tree_cons`, and `decl_attributes`.
- Depends on target globals and helpers such as `sh_cpu`, `TARGET_FPU_SINGLE`, `TARGET_HITACHI`, and `selected_atomic_model()`.

## Integration Points
- Connected to pragma registration elsewhere in the SH backend and invoked by the C-family frontend.
- Supplies the `TARGET_CPU_CPP_BUILTINS` implementation used by SH target headers and compilation units.
- Attribute names added here must match backend function-attribute handling in the core SH port.

## Risks
- Deferred-attribute handling is stateful; mistakes in list management could misapply target attributes to the wrong function.
- The CPU/FPU builtin matrix is dense and easy to regress when adding new CPU variants or renaming option flags.
- User code often keys feature selection off these macros, so seemingly small builtin changes can break headers or ABI shims.

## Test/Build Signals
- Frontend tests should cover each pragma and confirm the correct function attributes appear in dumps or generated code.
- Preprocessor tests should exercise CPU, FPU, FDPIC, endianness, and atomic-model macro combinations across SH variants.
- Backend integration tests should ensure pragma-driven attributes actually affect interrupt/trap code generation as intended.
