# Research: sources/gcc/gcc/config/vax/vax-protos.h

## Purpose
This header exposes the VAX backend entry points shared across target source files and machine descriptions. It is the declaration bridge between `vax.cc`, generated RTL code, and any other compilation unit that needs VAX-specific helpers.

## Important APIs/data structures
- Addressing and prologue APIs: `legitimate_constant_address_p`, `vax_expand_prologue`.
- PIC and condition-code helpers: `vax_acceptable_pic_operand_p`, `vax_select_cc_mode`, `cond_name`, `rev_cond_name`.
- Assembly printers: `print_operand_address`, `print_operand`.
- Wide-integer expansion helpers: `vax_expand_addsub_di_operands`, `vax_maybe_split_dimode_move`, `vax_output_int_move`, `vax_output_int_add`, `vax_output_int_subtract`.
- Floating helper: `check_float_value`.

## Control flow
- The header partitions declarations behind `#ifdef RTX_CODE` and `#ifdef REAL_VALUE_TYPE`, so only compilation units with the right GCC internal type context see the relevant prototypes.
- Machine descriptions and target code call these helpers indirectly during instruction expansion, printing, and constant validation.

## Dependencies
- Depends on GCC internal types such as `rtx`, `rtx_insn`, `machine_mode`, `REAL_VALUE_TYPE`, and `enum rtx_code`.
- Implementations live primarily in `vax.cc`.

## Integration points
- Ensures generated code and machine-description-generated C can call into `vax.cc` with correct signatures.
- The operand-printer declarations tie directly into `PRINT_OPERAND` and `PRINT_OPERAND_ADDRESS` macros from `vax.h`.
- The DI arithmetic helpers support split-pattern expansion in the VAX machine description.

## Risks
- Prototype drift between this header and `vax.cc` can cause compile failures or, in older C++ compatibility edges, subtle mismatches.
- Conditional declaration guards mean include order matters; missing `RTX_CODE` or `REAL_VALUE_TYPE` contexts can hide expected declarations.

## Test/build signals
- This file mainly contributes build-time checking: signature mismatches or missing includes should fail during VAX backend compilation.
- Because most declarations correspond to core codegen helpers, rebuilds that exercise machine descriptions provide strong coverage.
