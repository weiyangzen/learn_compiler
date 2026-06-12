# Research: sources/gcc/gcc/common/config/cris/cris-common.cc

## Purpose
This file implements CRIS common option handling for a small set of architecture-shaping command-line switches.

## Important APIs/Data Structures
The sole executable API is `cris_handle_option`, which mutates `x_target_flags` in response to ETRAX and data-alignment related options.

## Control Flow
The hook is deliberately lightweight: it records the effect of options such as `-metrax100`, `-m32bit`, `-m16bit`, and `-m8bit` by toggling flag groups in `opts->x_target_flags`. The comment notes semantic validation is deferred to `cris_option_override`, so this hook only captures raw state.

## Dependencies
It depends on CRIS target-flag macros like `MASK_SVINTO`, `MASK_ETRAX4_ADD`, `MASK_STACK_ALIGN`, and `MASK_ALIGN_BY_32`, plus the common hook initializer.

## Integration Points
The recorded target flags are consumed later by CRIS backend override logic and code generation.

## Risks
Because checks are intentionally deferred, this file can accept combinations that only fail later. That split makes maintenance harder if flag meanings evolve.

## Test/Build Signals
Signals come from option-processing tests that inspect resulting target flags and later backend diagnostics from `cris_option_override`.
