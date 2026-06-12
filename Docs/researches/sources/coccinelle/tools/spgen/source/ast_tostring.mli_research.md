# Research: sources/coccinelle/tools/spgen/source/ast_tostring.mli

## Purpose
Declares the public formatting surface for turning core `Ast_cocci` variants into strings used by `spgen`.

## Important APIs/Data Structures
- Exposes `meta_tostring`, `constant_tostring`, `struct_union_tostring`, `sign_tostring`, `const_vol_tostring`, `storage_tostring`, `inc_file_tostring`, `fix_tostring`, `arith_tostring`, `logic_tostring`, `unary_tostring`, and `whenmodifier_tostring`.

## Control Flow
No implementation here; the interface constrains the formatter set other modules can rely on.

## Dependencies
Tied to the `Ast_cocci` type definitions named in the signatures.

## Integration Points
Imported by code generators and metavariable extraction code to avoid reaching into implementation details.

## Risks
The interface is narrow by design. Any additional AST stringification needs a signature extension as well as implementation work.

## Test/Build Signals
Compilation of dependent modules is the main signal that the promised formatter API remains intact.
