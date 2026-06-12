# Research: sources/gcc/gcc/config/vxworks/_yvals.h

## Purpose
This header safely imports VxWorks’ `yvals.h` when the environment is expected to provide it, while disabling Dinkumware feature macros that are incompatible with G++’s standard library expectations.

## Important APIs/data structures
- Include guard `__GCC_YVALS_H`.
- Version/mode gate: `_VXWORKS_MAJOR_GE(7) || defined(__RTP__)`.
- Post-include overrides: `_HAS_CPP17`, `_HAS_CPP14`, `_HAS_CPP11`, all forced to `0`.

## Control flow
After including `_vxworks-versions.h`, the header checks whether `yvals.h` should exist: always on VxWorks 7+, and on pre-7 RTPs. In those cases it includes the system `yvals.h` and then undefines and resets several C++ feature-level macros to zero.

## Dependencies
The file depends on `_vxworks-versions.h` and the presence of system `yvals.h` in supported environments. The compatibility strategy assumes GCC’s C++ library should not inherit Dinkumware’s `_HAS_CPP*` settings.

## Integration points
It is used directly by `setjmp.h` and indirectly by `_yvals-wrapper.h`-based wrappers. It participates in GCC’s VxWorks header interposition layer rather than backend code generation.

## Risks
Forcing `_HAS_CPP11/14/17` to zero can be surprising if system headers begin using those macros for declarations GCC actually wants. The file therefore trades capability exposure for safety against Dinkumware/G++ mismatch.

## Test/build signals
Compile tests that include wrapped C++ headers on VxWorks with libstdc++ are the best signal. Successful avoidance of Dinkumware intrinsic mismatches and namespace issues is the intended build/runtime outcome.
