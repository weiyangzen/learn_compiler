# Research: sources/gcc/gcc/d/dmd/identifier.h

## Purpose
Defines the canonical identifier object used throughout the D front-end, including string storage, interning support, anonymous-name tagging, and printable representations.

## Important APIs/data structures
`Identifier` derives from `RootObject` and stores `value`, `isAnonymous_`, and a `DString`. Key APIs are `create`, `idPool`, `generateId`, `isValidIdentifier`, `toChars`, `toHChars2`, `getValue`, and `isAnonymous`. Equality is intentionally pointer-based through `equals`.

## Control flow
Typical flow is string input entering `idPool` or `create`, becoming an interned `Identifier*`, and then being reused across symbol tables and AST nodes. Consumers later call `toChars` for diagnostics or emission and rely on pointer identity for fast comparisons.

## Dependencies
Depends on `root/dcompat.h` for `DString`/`d_bool` and on `rootobject.h` for the object base class and `DYNCAST` contract.

## Integration points
Used everywhere identifiers appear: modules, imports, tokens, scope state, templates, Objective-C selectors, and codegen special cases. `tokens.h` stores `Identifier*` in token payloads, while `module.h`, `import.h`, and `scope.h` embed them in higher-level declarations.

## Risks
Pointer-based equality is fast but unforgiving: if interning is bypassed, semantic identity checks break. The header exposes multiple creation paths, so initialization discipline matters. Invalid or non-canonical identifier text would propagate widely because almost every AST node stores raw `Identifier*`.

## Test/build signals
Compilation depends on stable `Identifier` layout and methods. Runtime signals include deterministic identifier pooling, correct special-name detection, and readable symbol names in diagnostics and generated output.
