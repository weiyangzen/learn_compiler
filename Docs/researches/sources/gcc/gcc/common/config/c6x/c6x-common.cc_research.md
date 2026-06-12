# Research: sources/gcc/gcc/common/config/c6x/c6x-common.cc

## Purpose
This file supplies TI C6X common target defaults for optimization behavior and exception-unwind policy.

## Important APIs/Data Structures
The important pieces are `c6x_option_optimization_table` and `c6x_except_unwind_info`. The table enables register renaming, modulo scheduling, and reciprocal math by default at selected optimization levels.

## Control Flow
The unwind hook first honors configure-time SJLJ exceptions, then otherwise returns `UI_TARGET`, signaling that C6X uses a target-specific unwind scheme. Everything else is table-driven through default options.

## Dependencies
The file depends on GCC exception-configuration macros, C6X target defaults, and the common hook layer.

## Integration Points
Its unwind policy and optimization defaults are exported through `targetm_common` into generic option processing and exception setup.

## Risks
The main risk is ABI-sensitive unwind selection: returning `UI_TARGET` assumes downstream C6X runtime support is present and consistent. Optimization defaults can also materially affect scheduling quality.

## Test/Build Signals
Signals include correct exception-model selection under SJLJ versus target unwind configurations and expected scheduling defaults in C6X option tests.
