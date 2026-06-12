# Research: sources/gcc/gcc/testsuite/objc.dg/gnu-encoding/vector-defs.h

## Purpose
This header defines the vector and vector-wrapper types consumed by the struct-layout generator when it wants to cover GCC vector modes. It deliberately mirrors all modes recognized by `c_common_type_for_mode`.

## Important APIs/data structures
The file is mostly declarative and contributes compatibility surface rather than executable logic.

## Control flow
This file is primarily declarative. Control flow is pushed into the corresponding implementation files or generated tests that include this header.

## Dependencies
The file is largely self-contained and depends mostly on the surrounding testsuite include path.

## Integration points
The file feeds the GNU Objective-C encoding regression suite, either as a generator input, a runtime helper, or a common support header for generated tests.

## Risks
The main risk is silent drift between the compatibility declarations here and the runtime or generator behavior expected by downstream tests.

## Test/build signals
As a header, it is validated indirectly by the tests that include it.
