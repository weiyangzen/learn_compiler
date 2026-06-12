# Research: sources/gcc/gcc/config/sparc/sparc-c.cc

## Purpose
This file publishes SPARC-specific C/C++ preprocessor macros, especially architecture width and VIS capability level.

## Important APIs/Data Structures
- Single exported routine `sparc_target_macros`.
- Uses target feature predicates such as `TARGET_ARCH64`, `TARGET_VIS`, `TARGET_VIS2`, `TARGET_VIS3`, `TARGET_VIS3B`, `TARGET_VIS4`, and `TARGET_VIS4B`.

## Control Flow
When invoked by the front end, `sparc_target_macros` defines the base `sparc` builtin, asserts the machine/cpu class based on 32-bit versus 64-bit mode, and then emits the highest applicable `__VIS__`/`__VIS` value according to enabled vector-instruction support.

## Dependencies
It depends on `c-family/c-common.h`, the current preprocessing context `parse_in`, and SPARC backend feature macros.

## Integration Points
The SPARC target backend exposes this routine through `sparc-protos.h`; front-end macro initialization calls it as part of target builtin definition.

## Risks
Incorrect macro publication would affect conditional compilation in user code and system headers. Because only the highest VIS level is emitted, feature predicate ordering must remain correct.

## Test/Build Signals
Preprocessor tests for `cpu=sparc`, `machine=sparc64`, and `__VIS__` values are the main validation signal. The file is also a light build check that target feature macros remain available to the C front end.
