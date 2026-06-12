# Research: sources/gcc/gcc/c-family/c-warn.cc

## Purpose
This is the main shared warning engine for C-family front ends. It centralizes overflow, conversion, comparison, allocation, attribute, control-flow, macro, parameter, and packed-member diagnostics, and it also contains helper routines that shape high-quality source locations for those warnings.

## Important APIs/Data Structures
- Constant and overflow diagnostics:
  - `constant_expression_warning`
  - `constant_expression_error`
  - `overflow_warning`
- Expression and comparison warnings:
  - `warn_logical_operator`
  - `warn_tautological_cmp`
  - `warn_logical_not_parentheses`
  - `maybe_warn_bool_compare`
  - `maybe_warn_shift_overflow`
  - `check_for_xor_used_as_pow`
- Conversion diagnostics:
  - `warnings_for_convert_and_check`
  - helper `conversion_warning`
- Memory/allocation diagnostics:
  - `sizeof_pointer_memaccess_warning`
  - `warn_for_memset`
  - `warn_for_calloc`
  - `warn_for_alloc_size`
  - `warn_for_restrict`
- Declaration/control-flow diagnostics:
  - `check_main_parameter_types`
  - `do_warn_unused_parameter`
  - `warn_for_unused_label`
  - `warn_duplicated_cond_add_or_warn`
  - `do_warn_duplicated_branches_r`
  - `warn_for_multistatement_macros`
  - `diagnose_mismatched_attributes`
- Array/parameter diagnostics:
  - `warn_for_address_of_packed_member`
  - `warn_parms_array_mismatch`
  - internal `warn_parm_ptrarray_mismatch` and `warn_parm_array_mismatch`
- Key helper types and facilities:
  - `binary_op_rich_location` from `c-type-mismatch.h`
  - GCC trees, `gcc_rich_location`, `hash_map`, `auto_vec`, and line-map/macro-expansion utilities

## Control Flow
- Most entry points follow a common pattern: early exit if the warning option is disabled, normalize/fold the trees, suppress macro-heavy false positives, and then emit a targeted diagnostic with precise ranges.
- Logical and tautological warnings use structural reasoning over trees, including range construction and same-expression detection.
- Conversion warnings classify safety with `unsafe_conversion_p` and distinguish sign, real, imaginary, and value-changing cases.
- Parameter-array mismatch warnings walk nested pointer/array types across redeclarations, track bound references by parameter position, and choose between `-Warray-parameter` and `-Wvla-parameter`.
- Macro diagnostics inspect line maps and expansion provenance to avoid warning on intentionally macro-shaped code.
- Packed-member checks recursively inspect address-taking expressions and compare required type alignment against field and containing-record alignment.

## Dependencies
- Core GCC tree and target headers
- Diagnostic stack: `diagnostic.h`, `gcc-urlifier.h`, `intl.h`
- Front-end support: `c-common.h`, `c-family/c-type-mismatch.h`, `c-family/c-indentation.h`, `c-family/c-spellcheck.h`
- Layout/alignment helpers: `stor-layout.h`
- Sanitizer-related hooks: `asan.h`
- Macro/line mapping from the preprocessor infrastructure

## Integration Points
- Called broadly from C-family semantic analysis and expression-building code after folding, conversion, and declarator processing.
- Reuses `binary_op_rich_location` from `c-type-mismatch.cc` for better operand-centered diagnostics.
- Interacts with current function state (`cfun`, language-specific function data) for unused typedef and ASan-related bookkeeping.
- Many warnings map directly to user-visible options such as `-Woverflow`, `-Wconversion`, `-Wsign-compare`, `-Wrestrict`, `-Wduplicated-branches`, and `-Warray-parameter`.

## Risks
- The file is large and heterogeneous, so behavioral coupling across warning families is a maintenance risk.
- False-positive suppression depends heavily on exact tree shapes, macro provenance, and folding behavior.
- Several warnings are dialect-sensitive or option-sensitive, so regressions can appear only under narrow language/flag combinations.
- Rich diagnostic quality depends on location metadata being preserved through earlier front-end transformations.

## Test/Build Signals
- Build signal is successful compilation against a broad slice of GCC front-end infrastructure.
- Practical verification requires extensive diagnostics tests covering option gating, caret ranges, macro suppression, language-dialect differences, and redeclaration mismatch wording.
- The presence of many warning-option IDs in the file indicates this unit is exercised primarily by front-end diagnostic regression suites rather than standalone tests.
