# Research: sources/bison/data/skeletons/c-skel.m4

## Purpose
`c-skel.m4` is the dispatch skeleton for C parsers. It selects either the GLR runtime skeleton or the traditional yacc-style LALR skeleton and then includes the chosen implementation.

## Important APIs/Data Structures
- `b4_glr_if` and `b4_nondeterministic_if`: choose `glr.c` for ambiguous or nondeterministic parsing modes.
- `b4_used_skeleton`: macro variable holding the concrete C skeleton path.
- `b4_skeleton`: defaults to the basename of the selected skeleton.
- `m4_include(b4_used_skeleton)`: dispatch handoff.

## Control Flow
- GLR and nondeterministic modes override the default with `glr.c`.
- If no override is set, the file defaults to `yacc.c`.
- It then records the selected skeleton name and includes the implementation file.

## Dependencies
- Bison M4 mode predicates and `b4_skeletonsdir`.
- Concrete runtime skeletons `glr.c` and `yacc.c`.

## Integration Points
- Acts as the standard entry point for C parser generation.
- Keeps mode selection separate from the much larger implementation skeletons.

## Risks
- Any new parser mode added elsewhere must be reflected here or dispatch will be incorrect.
- The dispatch file assumes `glr.c` is valid for both explicit GLR and nondeterministic modes.

## Test/Build Signals
- C grammar generation with and without `%glr-parser` is the direct test matrix for this file.
- Failures that switch the wrong runtime skeleton usually surface as large downstream codegen mismatches.
