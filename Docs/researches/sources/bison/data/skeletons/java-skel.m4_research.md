# Research: sources/bison/data/skeletons/java-skel.m4

## Purpose
`java-skel.m4` is the Java skeleton dispatcher. It does not implement parsing logic itself; instead it validates that unsupported parser modes are not requested for Java and then delegates generation to the actual Java parser skeleton, currently `lalr1.java`.

## Important APIs/Data Structures
- `b4_glr_if(...)` rejects `%glr-parser` for Java.
- `b4_nondeterministic_if(...)` rejects `%nondeterministic-parser` for Java.
- `m4_define_default([b4_used_skeleton], ...)` chooses the real Java backend file, defaulting to `b4_skeletonsdir/[lalr1.java]`.
- `m4_define_default([b4_skeleton], ...)` records the selected skeleton basename for identification strings in generated output.
- `m4_include(b4_used_skeleton)` is the final dispatch step.

## Control Flow
- On inclusion, the file immediately checks incompatible grammar modes and emits complaints instead of trying to degrade gracefully.
- If no alternate Java skeleton was preselected, it binds `b4_used_skeleton` to `lalr1.java`.
- It then exposes the resolved skeleton name via `b4_skeleton`.
- Control transfers completely to the selected skeleton via `m4_include`; after that point this file contributes no further runtime code.

## Dependencies
- Relies on core bison/m4 helper macros such as `b4_glr_if`, `b4_nondeterministic_if`, `b4_complain`, `b4_skeletonsdir`, and `b4_basename`.
- Depends on `lalr1.java` being available as the Java backend implementation.

## Integration Points
- Acts as the entry skeleton when Java output is selected in Bison's code-generation pipeline.
- Feeds `b4_skeleton` into downstream identification/version text emitted by `java.m4` and `lalr1.java`.
- Provides the front-door policy boundary for Java backend feature support by refusing GLR/nondeterministic requests early.

## Risks
- Support is intentionally narrow. Any future Java backend beyond `lalr1.java` must override `b4_used_skeleton` correctly or generation will silently keep using the default.
- Since it only validates two unsupported modes, other Java-specific constraints must be enforced in downstream skeletons; missing checks would slip past this dispatcher.
- Dispatch is string/macro based, so a wrong `b4_used_skeleton` override would fail late during m4 inclusion or generate inconsistent identification strings.

## Test/Build Signals
- The file is tiny, so correctness is mostly signaled by whether Java skeleton selection succeeds and whether unsupported modes produce explicit complaints.
- Useful coverage includes: normal Java generation, explicit alternate `b4_used_skeleton` override, `%glr-parser` rejection, and `%nondeterministic-parser` rejection.
