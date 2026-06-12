# Research: sources/bison/data/skeletons/d-skel.m4

## Purpose
`d-skel.m4` is the dispatch skeleton for D parsers. It routes normal D parser generation to `lalr1.d` and explicitly rejects GLR or nondeterministic parser modes.

## Important APIs/Data Structures
- `b4_glr_if` and `b4_nondeterministic_if`: emit `b4_complain` diagnostics instead of switching to another runtime.
- `b4_used_skeleton`: defaults to `lalr1.d`.
- `b4_skeleton`: derived from the selected file basename.
- `m4_include(b4_used_skeleton)`: final implementation inclusion.

## Control Flow
- The file first checks for unsupported parser modes and emits complaints for either GLR or nondeterministic parsing.
- It then defaults to the D LALR skeleton and includes it.

## Dependencies
- The generic Bison M4 environment for mode predicates, diagnostics, and skeleton-directory lookup.
- The concrete D implementation skeleton `lalr1.d`.

## Integration Points
- Provides a clean front door for D parser generation while keeping unsupported-mode policy near the mode dispatch.
- Works with `d.m4`-based code generation indirectly through `lalr1.d`.

## Risks
- Unsupported-mode handling is entirely declarative here; if D ever gains GLR support, this file must be updated or the feature stays hard-disabled.
- The dispatch file assumes the only supported backend is `lalr1.d`.

## Test/Build Signals
- Standard D parser generation validates the default include path.
- Tests that request GLR or nondeterministic D parsing should fail with the complaints emitted here.
