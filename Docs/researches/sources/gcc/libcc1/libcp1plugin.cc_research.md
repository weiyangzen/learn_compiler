# Research: sources/gcc/libcc1/libcp1plugin.cc

## Purpose
This file implements the GCC plugin behind the remote C++ front-end API. It is the largest libcc1 unit because it must map GDB requests onto C++ front-end internals including scopes, bindings, templates, classes, expressions, overload resolution, and address rewriting.

## Important APIs/Data Structures
- Scope/oracle machinery:
  - `plugin_binding_oracle`
  - `plugin_pragma_push_user_expression`
  - `plugin_pragma_pop_user_expression`
  - `supplement_binding`
  - `reactivate_decl`
- Address handling:
  - `build_decl_addr_value`
  - `record_decl_address`
  - `address_rewriter`
  - `rewrite_decls_to_addresses`
- Representative RPC families:
  - declaration/type builders
  - template and namespace helpers
  - expression construction helpers
  - static-assert and constant helpers
  - `plugin_error`
- Startup entrypoint `plugin_init`.

## Control Flow
1. `plugin_init` delegates common startup to `generic_plugin_init`, registers pragma and pre-genericize hooks, then exposes all `gcc-cp-fe.def` methods as RPC callbacks.
2. When a user-expression pragma is seen, the plugin enters a special scope-management path: it installs the binding oracle, synchronizes with GDB through `enter_scope`, and may reconstruct local bindings from the prior function context.
3. RPC handlers build or look up C++ trees, types, declarations, and expressions while preserving them in `current_context`.
4. Before lowering, `rewrite_decls_to_addresses` walks the expression tree so unresolved external references can be replaced by dereferenced absolute addresses from GDB.
5. A matching pop pragma later unwinds the synthetic scope state and synchronizes with GDB through `leave_scope`.

## Dependencies
- Deeply dependent on GCC C++ front-end internals such as `cp-tree.h`, binding levels, templates, overload machinery, `function.h`, and name lookup rules.
- Uses shared libcc1 pieces from `marshall-cp.hh`, `rpc.hh`, `context.hh`, and transport/callback headers.
- Method surface is defined declaratively by `gcc-cp-fe.def`.

## Integration Points
- Paired with `libcp1.cc` on the GDB side.
- Shares generic plugin startup from `context.cc` and transport semantics from `connection.cc`/`rpc.hh`.
- Implements nearly all concrete behavior of the remote C++ front-end API exposed to GDB.

## Risks
- This file mirrors subtle pieces of GCC C++ name binding behavior locally, including copied logic like `supplement_binding`; upstream changes can create semantic drift.
- Synthetic scope recreation is complex and stateful; desynchronization with GDB can corrupt lookup context for later RPCs.
- Because the file is large and front-end-internal, regressions can appear as semantic miscompilations rather than clean build failures.

## Test/Build Signals
- Strong build signal: this file is a sensitive indicator of GCC C++ internal API changes.
- Runtime signal: C++ user-expression parsing, binding resolution, `this` handling, and template/type reconstruction all exercise this unit.
- The pragma-based scope protocol is a clear integration seam that should be covered by any end-to-end libcp1 tests.
