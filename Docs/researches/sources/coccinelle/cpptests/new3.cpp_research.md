# Research: sources/coccinelle/cpptests/new3.cpp

## Purpose
Acts as a focused C++ parser or matcher fixture in `cpptests`, centered on the `new3` feature family. The filename and source shape indicate coverage for new3 and whether that construct should be accepted, transformed, or rejected.

## Important APIs/Data Structures
declared types: `A`, `B`, `C` functions/constructs: `A`, `C`, `n1`, `n2`, `assert`, `n3`, `n4`, `n5` notable C++ keywords: `new`, `struct`

## Control Flow
Control flow is intentionally shallow. These fixtures mostly exist so the front-end encounters one specific declaration or expression pattern; the decisive path is usually whether the syntax tree is built correctly or a known-invalid form is rejected.

## Dependencies
direct includes: `cassert`, `iostream`. Dependencies are mostly parser-level. Unresolved names are acceptable because these files target syntactic and matching behavior more than fully linked standalone programs.

## Integration Points
Integrates with the Coccinelle C++ regression corpus. Each file is a narrow input case used to exercise one language construct without the noise of a full production source file.

## Risks
This is an acceptance-style micro-fixture, so the main risk is false confidence from passing one narrow example while broader variants remain broken. Small fixtures also miss interactions with templates, macros, preprocessing state, and surrounding declarations.

## Test/Build Signals
The strongest signal is successful parsing and any expected semantic-patch behavior in the harness. These files are corpus inputs, so parser/test outcomes matter more than standalone compiler cleanliness.
