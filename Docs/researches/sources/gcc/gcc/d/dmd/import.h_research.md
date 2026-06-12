# Research: sources/gcc/gcc/d/dmd/import.h

## Purpose
Defines the AST node representing a D `import` declaration, including package path, aliasing, selective imports, visibility, and resolved module/package targets.

## Important APIs/data structures
`Import` derives from `Dsymbol` and stores `packages`, module `id`, optional `aliasId`, `isstatic`, `visibility`, selective import `names`/`aliases`, resolved `mod` and `pkg`, and synthesized `aliasdecls`. Exposed APIs are `kind`, `visible`, `syntaxCopy`, and `accept`.

## Control flow
The node starts as parsed syntax, then semantic analysis resolves `packages` and `id` into `pkg`/`mod` and may synthesize alias declarations for selective bindings. Downstream, visitors such as `ImportVisitor` in `imports.cc` turn the resolved import into backend/debug metadata.

## Dependencies
Depends on `dsymbol.h` for the symbol base hierarchy and uses forward declarations for `Identifier`, `Scope`, `Module`, and `Package`.

## Integration points
Connects directly to `module.h` and `imports.cc`. `statement.h` also wraps import lists in `ImportStatement` for statement-context imports. Selective import alias declarations are integration points with name lookup and symbol-table insertion.

## Risks
The node mixes syntax (`packages`, `names`) and semantic outputs (`mod`, `pkg`, `aliasdecls`), so partially resolved states are easy to mishandle. Static imports and visibility rules also make lookup behavior context-sensitive.

## Test/build signals
Build signal is the ability to compile visitor and module code against this layout. Functional signals include correct import resolution, selective alias binding, and correct imported-symbol reporting from `imports.cc`.
