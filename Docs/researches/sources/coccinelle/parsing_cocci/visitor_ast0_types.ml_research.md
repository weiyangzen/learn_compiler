# Research: sources/coccinelle/parsing_cocci/visitor_ast0_types.ml

## Purpose
Defines the record and function types that parameterize AST0 visitors. It acts as the type vocabulary shared by the generic traversal implementation and all client code that plugs custom behavior into it.

## Important APIs/Data Structures
Key records are `all_functions`, `combiner_rec_functions`, `combiner_functions`, `rebuilder_rec_functions`, `rebuilder_functions`, and `combiner_rebuilder_functions`. Supporting aliases such as `inout`, `combiner_inout`, `cmcode`, `ccode`, `rmcode`, `rcode`, `rcmcode`, and `rccode` encode the callback calling conventions for accumulate-only, rebuild-only, and combined traversals.

## Control Flow
This file does not execute logic; its control flow role is structural. The record layouts define exactly which recursive entry points a constructed visitor must provide and how hooks are threaded through the traversal.

## Dependencies
Imports `Ast0_cocci` as `Ast0` and `Ast_cocci` as `Ast`. Every type in the records is anchored to those AST modules.

## Integration Points
`visitor_ast0.ml` constructs values of these record types, and downstream analyzers consume them. Any new AST category added here becomes a new integration requirement for both visitor builders and their clients.

## Risks
Because these records enumerate the traversal surface explicitly, omissions or inconsistent naming can create subtle mismatches between interface, implementation, and callers. The type layer is also verbose enough that maintainers may miss duplicated or stale fields during AST refactors.

## Test/Build Signals
Compilation is the immediate signal: all visitor builders and users must agree on these record shapes. Behavioral confidence comes from consumers that exercise each record field through real traversals.
