# Research: sources/gcc/gcc/common/config/alpha/alpha-common.cc

## Purpose
This file defines DEC Alpha's common target-hook overrides for optimization defaults, initial option state, and a small amount of Alpha-specific option validation.

## Important APIs/Data Structures
The key pieces are `alpha_option_optimization_table`, `alpha_option_init_struct`, and `alpha_handle_option`. The optimization table enables redundant extension removal via `OPT_free` at `-O2` and above.

## Control Flow
Initialization is simple: `alpha_option_init_struct` enables section anchors when building for OpenVMS. `alpha_handle_option` switches on decoded option codes, turning on soft-float when `-mno-fp-regs` is selected, enabling IEEE conformance for `-mieee` variants, and validating that `-mtls-size=` is one of `16`, `32`, or `64`.

## Dependencies
The file depends on GCC option decoding, Alpha target flag macros such as `MASK_SOFT_FP` and `MASK_IEEE_CONFORMANT`, and the common hook initializer path.

## Integration Points
Its behavior is exported through `targetm_common`, so the generic option-processing pipeline calls into Alpha's hook during command-line handling and default optimization setup.

## Risks
Only a narrow set of Alpha options is validated here; other semantic checks must happen elsewhere. The TLS-size restriction is also hard-coded, so any ABI expansion has to be updated in lockstep.

## Test/Build Signals
Useful signals are Alpha option-parsing diagnostics, correct default enabling of section anchors on OpenVMS builds, and the presence of `OPT_free` defaults at higher optimization levels.
