# Research: sources/gcc/gcc/config/i386/i386-opts.h

## Purpose
This header defines x86-specific option enums and small configuration domains shared across the backend. It is a compact contract file for option values rather than option-processing logic.

## Important APIs/data structures
- `enum stringop_alg`: names the backend's memcpy/memset expansion strategies, populated from `stringop.def`.
- `enum calling_abi`: distinguishes `SYSV_ABI` and `MS_ABI`.
- `enum fpmath_unit`: bitmask-like selection of `FPMATH_387` and `FPMATH_SSE`.
- `enum tls_dialect`: TLS lowering dialect choices `GNU`, `GNU2`, and `SUN`.
- `enum cmodel`: code-model variants for 32-bit, small/medium/large, and PIC-specific x86-64 layouts.
- `enum pmode`: address-mode width choice `PMODE_SI` vs `PMODE_DI`.
- `enum ix86_align_data`, `enum asm_dialect`, `enum ix86_veclibabi`, `enum stack_protector_guard`, and `enum prefer_vector_width`: additional option domains consumed by option parsing and code generation.
- Hardening/speculation enums:
  `indirect_branch`, `instrument_return`, `harden_sls`.
- Memory tagging / APX-related enums:
  `lam_type` and bitmask-valued `apx_features`.

## Control flow
- There is no runtime control flow here.
- These enums are consumed by option parsers, attribute validators, pass-gating logic, and code generators that need stable named values for x86 option state.

## Dependencies
- Depends only on basic C/C++ preprocessing and the generated `stringop.def` list for `enum stringop_alg`.
- The chosen numeric encodings matter to consumers:
  some enums are plain ordinal domains, while others intentionally use bit flags (`harden_sls`, `apx_features`, and effectively `fpmath_unit`).

## Integration points
- `i386-options.cc` uses nearly every enum here when normalizing command-line and attribute options.
- Prologue/epilogue code, indirect-branch hardening, stack protection, veclib dispatch, and vectorizer preference code all use these values as shared vocabulary.
- Headers like `i386-protos.h` and target-specific generated option code rely on these enum names to keep declarations readable.

## Risks
- Numeric value changes would be high risk because multiple files assume specific meanings, especially for bitmask-style enums.
- Adding new enum values requires coordinated updates in parsers, pretty-printers, diagnostics, and feature exporters; missing one causes silent configuration skew.
- `stringop_alg` is generated from `stringop.def`, so ordering changes there ripple into strategy parsing and diagnostics.

## Test/build signals
- Compile-time success across the x86 backend is the primary signal because these enums are shared broadly.
- Option/attribute tests that exercise code models, ABI selection, FPMATH modes, APX features, stack protector variants, and speculation hardening indirectly validate this header's contracts.
- Build failures are likely if `stringop.def` and users of `last_alg` drift out of sync.
