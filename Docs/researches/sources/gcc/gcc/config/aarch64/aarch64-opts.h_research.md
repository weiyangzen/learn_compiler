# Research: sources/gcc/gcc/config/aarch64/aarch64-opts.h

## Purpose
This header centralizes AArch64 target option enums and lightweight type definitions that are shared across option handling, architecture selection, tuning, and code-generation policy decisions.

## Important APIs/data structures
- `aarch64_isa_mode` and `aarch64_feature_flags` describe feature/ISA-state storage.
- `enum aarch64_cpu` and `enum aarch64_arch` are generated from `aarch64-cores.def` and `aarch64-arches.def`.
- Policy enums include `aarch64_tls_type`, `aarch64_code_model`, `aarch64_tp_reg`, `aarch64_sve_vector_bits_enum`, `stack_protector_guard`, `aarch64_key_type`, `aarch64_autovec_preference_enum`, `aarch64_ldp_stp_policy`, and `aarch64_early_ra_scope`.
- The file also exposes constants like `AARCH64_NUM_ABI_ATTRIBUTES` and `AARCH64_NUM_ISA_MODES`.

## Control flow
- The header is declarative only. It is included by option-parsing and backend code that needs shared enum values.
- Some definitions are gated by `#ifndef USED_FOR_TARGET`, keeping host-side support types like `bbitmap` out of target-only compilation contexts.

## Dependencies
- Includes `bbitmap.h` for feature-flag storage on the host side.
- Pulls generated content from `aarch64-isa-modes.def`, `aarch64-cores.def`, `aarch64-arches.def`, and `aarch64-tuning-enums.def`.

## Integration points
- Option parsers and target hooks use these enums to interpret command-line switches and tune-model choices.
- `aarch64_ldp_stp_policy` is consumed by pair-fusion and JSON tuning serialization/parsing.
- CPU/arch enums anchor architecture tables and tune-model selection elsewhere in the backend.

## Risks
- This header is a contract surface: enum reordering or removal can break generated tables and option mappings in subtle ways.
- Shared generated definitions must remain aligned with the corresponding `.def` files and any external tables indexed by these enums.
- Some enums encode ABI-relevant behavior, such as code model and TLS model selection.

## Test/build signals
- Compile-time generation from `.def` files is the primary build signal.
- Because many target subsystems include this header, errors here tend to produce broad compile failures rather than isolated misbehavior.
- Feature and option regression tests are the main behavioral validation path.
