# Research: sources/gcc/gcc/config/pa/pa-protos.h

## Purpose
This header is the exported prototype surface for the PA backend implementation. It declares assembler-output helpers, expander/output routines used by machine descriptions, frame helpers, ABI hooks, and a small number of utility predicates shared across the PA target.

## Important APIs/data structures
- Under `#ifdef RTX_CODE`, the file declares many instruction-output helpers such as `pa_output_and`, `pa_output_move_double`, `pa_output_call`, `pa_output_div_insn`, `pa_print_operand`, `pa_encode_label`, `pa_adjust_insn_length`, and `pa_legitimize_reload_address`.
- ABI/frame/export helpers outside the guard include `pa_compute_frame_size`, `pa_expand_prologue`, `pa_expand_epilogue`, `pa_can_use_return_insn`, `pa_initial_elimination_offset`, `pa_function_arg_size`, `pa_output_function_label`, and `hppa_profile_hook`.
- Symbol/BSS output helpers: `pa_asm_output_aligned_bss`, `pa_asm_output_aligned_common`, `pa_asm_output_aligned_local`, `pa_hpux_asm_output_external`.
- Data exports: `extern const int pa_magic_milli[]`.

## Control flow
The header itself is non-executable. It exists so PA machine descriptions, target macros, and companion headers such as `elf.h`, `pa-linux.h`, and `pa-openbsd.h` can call into PA backend implementation code with the correct signatures. The `RTX_CODE` guard separates RTL-heavy declarations from more generally available target helpers.

## Dependencies
- Depends on GCC types like `rtx`, `rtx_insn`, `machine_mode`, `tree`, and `poly_int64`.
- Couples to the main PA backend implementation file(s) that define the declared symbols.
- Is referenced by PA subtarget headers included in this work item, especially for assembler-output hooks.

## Integration points
- `elf.h` routes `ASM_OUTPUT_EXTERNAL` to `pa_hpux_asm_output_external`.
- `pa-linux.h` and `pa-netbsd.h` rely on `pa_output_function_label` and `pa_encode_label`.
- `pa-openbsd.h` relies on `pa_asm_output_aligned_common` and `pa_asm_output_aligned_local`.
- Core PA target macros in the main PA header use `pa_initial_elimination_offset` and `hppa_profile_hook`.

## Risks
- This is a broad declaration hub; signature drift would ripple across machine-description generated code and multiple PA subtargets.
- The `RTX_CODE`/`TREE_CODE` partitioning has to stay aligned with include order and compilation modes to avoid incomplete-type issues.

## Test/build signals
- Strong build signal comes from successful compilation of PA backend sources and generated insn output that references these declarations.
- Subtarget smoke tests for Linux, HP-UX, NetBSD, and OpenBSD indirectly validate the assembler-output helper declarations routed through this header.
