# Research: sources/gcc/gcc/generic-match.h

## Purpose
`generic-match.h` declares the overload set for `generic_simplify`, the entry points into GCC's generated generic-tree simplifier.

## Important APIs/Data Structures
- Three function declarations:
  - `tree generic_simplify (location_t, enum tree_code, tree, tree);`
  - `tree generic_simplify (location_t, enum tree_code, tree, tree, tree);`
  - `tree generic_simplify (location_t, enum tree_code, tree, tree, tree, tree);`
- Include guard: `GCC_GENERIC_MATCH_H`.

## Control Flow
There is no executable logic in this header. It exists to expose the generated simplifier entry points to callers such as `fold_unary_loc`, `fold_binary_loc`, and `fold_ternary_loc`, which the file comment explicitly names as the intended consumers.

## Dependencies
- Implicitly depends on prior visibility of `tree`, `location_t`, and `enum tree_code` from surrounding includes in translation units that use it.
- Paired conceptually with generated `generic-match.cc` and its helper preamble `generic-match-head.cc`.

## Integration Points
- Serves as the narrow API boundary between callers in folding code and the generated simplifier implementation.
- The comment states these are not a public API, which signals internal GCC-only use and low compatibility guarantees outside the folding call sites.

## Risks
- Because the header does not include type-defining headers itself, incorrect include ordering in users would produce compile failures.
- The overload set is fixed to unary/binary/ternary-like forms; extending generated simplification to wider arities would require interface changes here.

## Test/Build Signals
- Verification is indirect: code that includes this header and links against generated `generic-match.cc` must compile and resolve the declared overloads.
- Any mismatch between generated implementation signatures and these declarations would appear as compile or link errors.
