# Research: sources/gcc/gcc/d/dmd/scope.h

## Purpose
Defines the semantic-analysis scope frame, which carries lexical ownership, flow-analysis context, access/linkage settings, preview flags, CTFE state, and assorted per-scope bookkeeping.

## Important APIs/data structures
Enums `CSX` and `Contract` encode constructor/control-flow and contract state. `Scope` stores enclosing scope links, current module/symbol/function/statement context, break/continue/goto-sensitive state, speculative template-instantiation state, alignment/namespace/linkage/visibility/storage settings, preview flags, user attributes, documentation-anchor data, and several boolean bitflag accessors such as `ctfe`, `inCfile`, `fullinst`, and `traitsCompiles`.

## Control flow
Semantic passes push and mutate `Scope` as they descend the AST. The many flag accessors let passes track whether code is in constructors, contracts, template constraints, CTFE, ImportC mode, or speculative instantiation. Flow-sensitive fields like `lastVar`, `switchStatement`, `tryFinally`, and `sbreak` constrain later statement validation.

## Dependencies
Depends on `dsymbol.h` and many forward-declared declaration/statement helper types.

## Integration points
Consumed heavily by semantic routines declared elsewhere, including initializer semantics, template parameter declaration, type semantics, and statement processing. It also carries `CPPNamespaceDeclaration` and linkage state used by interop features.

## Risks
`Scope` is a dense mutable context object with many orthogonal flags, so invalid combinations are possible. Speculative instantiation and CTFE state are especially easy to leak across nested scopes if push/pop discipline is imperfect.

## Test/build signals
Signals include correct access checking, constructor/contract validation, CTFE gating, ImportC behavior, and reliable break/continue/goto diagnostics in statement semantics.
