# Research: sources/gcc/gcc/testsuite/objc.dg/gnu-encoding/generate-random.h

## Purpose
This header declares the private random-state struct and the deterministic random-generator entry points used by the struct-layout test generator. It is the shared API between the reentrant and non-reentrant implementations.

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
