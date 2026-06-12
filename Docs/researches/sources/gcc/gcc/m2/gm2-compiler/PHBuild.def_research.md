# Research: sources/gcc/gcc/m2/gm2-compiler/PHBuild.def

## Purpose
`PHBuild.def` declares a parser entry point with error recovery for GNU Modula-2. The module comment states that this pass also resolves hidden types, so it represents a high-level parse-and-repair stage rather than a low-level token utility.

## Important APIs/Data Structures
- The entire public surface is `CompilationUnit() : BOOLEAN`.
- No data structures are exposed. This is intentionally a narrow façade over a larger parser implementation.

## Control Flow
The file is interface-only. Its contract implies a simple top-level flow:
1. Caller invokes `CompilationUnit`.
2. The implementation parses one compilation unit with recovery enabled.
3. The boolean result reports whether the input is still usable for later passes.

## Dependencies
No imports appear in the definition file, so dependencies are abstracted away. The description implies dependence on the lexer, parser state, hidden-type resolution logic, and later-pass gating.

## Integration Points
- Acts as a top-level semantic gate between lexical/parsing infrastructure and later compiler passes.
- Its boolean result is intended to determine whether future passes should continue.

## Risks
- A single boolean compresses a lot of parser state, so callers may have limited insight into partial-recovery quality.
- Hidden-type resolution living in a parser-oriented pass can blur phase boundaries and make maintenance harder.

## Test/Build Signals
- The file is a small definition module with one exported parser entry.
- Build correctness depends on interface compatibility with the implementation module.
- Real validation likely comes from end-to-end compiler tests that exercise parse recovery and hidden-type repair.
