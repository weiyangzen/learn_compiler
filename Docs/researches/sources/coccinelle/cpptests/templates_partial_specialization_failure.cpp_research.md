# Research: sources/coccinelle/cpptests/templates_partial_specialization_failure.cpp

## Purpose
Acts as a focused C++ parser or matcher fixture in `cpptests`, centered on the `templates_partial_specialization_failure` feature family. The filename and source shape indicate coverage for templates, partial, specialization, failure and whether that construct should be accepted, transformed, or rejected.

## Important APIs/Data Structures
declared types: `T`, `ts`, `ns` functions/constructs: `f`, `h`, `g`, `main` notable C++ keywords: `class`, `struct`, `template`

## Control Flow
Control flow is intentionally shallow. These fixtures mostly exist so the front-end encounters one specific declaration or expression pattern; the decisive path is usually whether the syntax tree is built correctly or a known-invalid form is rejected.

## Dependencies
Dependencies are mostly parser-level. Unresolved names are acceptable because these files target syntactic and matching behavior more than fully linked standalone programs.

## Integration Points
Integrates with the Coccinelle C++ regression corpus. Each file is a narrow input case used to exercise one language construct without the noise of a full production source file.

## Risks
This is a failure-oriented case, so the main risk is accidentally accepting or rewriting syntax that should remain unsupported or rejected. Small fixtures also miss interactions with templates, macros, preprocessing state, and surrounding declarations.

## Test/Build Signals
The strongest signal is an expected parse or transformation failure in the harness; a sudden success may indicate that an error path changed. These files are corpus inputs, so parser/test outcomes matter more than standalone compiler cleanliness.
