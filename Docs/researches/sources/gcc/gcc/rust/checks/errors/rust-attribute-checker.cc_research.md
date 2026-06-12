# Research: sources/gcc/gcc/rust/checks/errors/rust-attribute-checker.cc

## Purpose
This file implements a pre-expansion attribute checker focused on contextual misuse of attributes that affect macro expansion or parsing, especially proc-macro attributes and malformed `path` attribute inputs.

## Important APIs/Data Structures
- `AttributeChecker::go(AST::Crate&)` starts traversal.
- Local helpers `is_proc_macro_type`, `check_proc_macro_non_function`, and `check_proc_macro_non_root` enforce proc-macro placement rules.
- `visit(AST::Attribute&)` special-cases `cfg_attr`, parsing it and suppressing diagnostics when the predicate is false.
- Most visitor overrides are no-ops; targeted checks happen on modules, items, blocks, and `MetaItemPathExpr`.

## Control Flow
- The checker traverses the AST and inspects outer attributes on modules, items, impls, and blocks.
- Proc-macro attributes are rejected on non-functions and on nested/root-invalid positions.
- `visit(AST::BlockExpr&)` scans statement items inside blocks to reject nested proc-macro exports.
- `visit(AST::MetaItemPathExpr&)` validates `#[path = ...]` style meta items and reports malformed non-literal expressions.

## Dependencies
- Depends on attribute lookup helpers, diagnostics, attribute value constants, and session config for `cfg_attr` evaluation.

## Integration Points
- Complements the builtin attribute checker rather than replacing it; this pass is about contextual validity before macro expansion.

## Risks
- The enormous visitor surface is mostly stubbed, so only a focused subset of attributes is validated here.
- Proc-macro placement logic is duplicated conceptually with later proc-macro/privacy checks.
- `cfg_attr` handling depends on correct predicate evaluation to avoid false diagnostics.

## Test/Build Signals
- Diagnostics are direct and context-sensitive, so attribute-placement regression tests are the main signal.
- Build correctness depends on AST attribute interfaces remaining stable across the large override set.
