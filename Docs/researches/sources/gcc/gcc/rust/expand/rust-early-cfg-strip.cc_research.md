# Research: sources/gcc/gcc/rust/expand/rust-early-cfg-strip.cc

## Purpose
Implements a small pre-expansion AST pass that strips or expands crate-level `cfg` attributes earlier than the main macro expansion pipeline can handle.

## Important APIs/Data Structures
- `EarlyCfgStrip::go(AST::Crate&)`: public entry point.
- `EarlyCfgStrip::visit(AST::Crate&)`: overridden crate visitor.
- `expand_cfg_attrs(crate.inner_attrs)`: key helper call from `rust-cfg-strip.h`.

## Control Flow
`go` simply calls `visit(crate)`. The overridden `visit(AST::Crate&)` first runs `expand_cfg_attrs` on the crate’s inner attributes, then delegates to `AST::DefaultASTVisitor::visit(crate)` to continue traversal. The file intentionally limits itself to early handling of crate-level attribute state before broader expansion.

## Dependencies
- `rust-early-cfg-strip.h`.
- `rust-cfg-strip.h` for `expand_cfg_attrs`.

## Integration Points
- Intended to run before normal macro expansion for cases where waiting until later passes would be too late.
- Works specifically on `crate.inner_attrs`, then hands off to the standard AST visitor infrastructure.

## Risks
- The pass is intentionally narrow; anything outside `crate.inner_attrs` is left to later passes, so ordering mistakes elsewhere could produce inconsistent cfg behavior.
- There is no local diagnostic path here, so failures depend entirely on `expand_cfg_attrs` behavior in another file.

## Test/Build Signals
No tests or diagnostics are present. Useful signals are whether crate-level cfg-gated content disappears or remains correctly before later expansion stages run.
