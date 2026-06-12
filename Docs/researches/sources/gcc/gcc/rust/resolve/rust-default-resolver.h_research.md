# Research: sources/gcc/gcc/rust/resolve/rust-default-resolver.h

## Purpose
This header declares `DefaultResolver`, the common AST visitor base for resolver passes in the new name-resolution pipeline. It encapsulates traversal defaults and exposes overridable hooks where specialized passes need different behavior.

## Important APIs/Data Structures
- Inheritance from `AST::DefaultASTVisitor` and `using AST::DefaultASTVisitor::visit`.
- Overridden visit methods for lexical scopes, item scopes, closures, matches, constants, statics, and extern crates.
- Customization hooks: `visit_if_let_patterns(...)`, `maybe_insert_big_self(...)`, `visit_impl_type(...)`, `visit_extern_crate(...)`, and `visit_closure_params(...)`.
- Protected member `NameResolutionContext &ctx` shared by all derived resolvers.

## Control Flow
Derived passes call inherited `visit(...)` methods to get standard subtree traversal plus scope handling. Where a pass needs extra work before or after default recursion, it overrides the relevant visitor or one of the narrow hook methods.

## Dependencies
The header depends on the AST visitor framework and on `rust-name-resolution-context.h` for the shared resolver state.

## Integration Points
This class is the main contract between AST traversal and the new resolver state machine. `TopLevel`, `Early`, and `Late` all build on this type rather than reimplementing AST walking from scratch.

## Risks
The class mixes default behavior with semantic hooks, so a new pass can accidentally inherit more behavior than intended. Because `ctx` is mutable shared state, subclasses must preserve the visit ordering assumptions established by the base class.

## Test/Build Signals
This header is pure declaration surface. Its practical verification comes from compiling the derived passes and from downstream resolver tests rather than from any local checks.
