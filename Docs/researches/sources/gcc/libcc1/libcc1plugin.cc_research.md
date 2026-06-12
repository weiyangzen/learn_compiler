# Research: sources/gcc/libcc1/libcc1plugin.cc

## Purpose
This file implements the GCC plugin that services remote C front-end requests coming from GDB through libcc1. It translates RPC calls into GCC C front-end tree construction and symbol-binding operations, wires in user-expression pragmas, and rewrites unresolved decl references to concrete addresses before genericization.

## Important APIs/Data Structures
- Oracle and pragma hooks:
  - `plugin_binding_oracle`
  - `plugin_pragma_user_expression`
  - `plugin_init_extra_pragmas`
- Address translation machinery:
  - `address_rewriter`
  - `rewrite_decls_to_addresses`
  - `plugin_context::address_map`
- Representative RPC entrypoints:
  - `plugin_build_decl`
  - `plugin_bind`
  - `plugin_tagbind`
  - `plugin_build_pointer_type`
  - record/union/enum builders and finishers
  - constant/type/expression construction helpers
  - `plugin_error`
- Startup entrypoint `plugin_init`.

## Control Flow
1. `plugin_init` calls `generic_plugin_init`, which establishes `current_context` and performs the handshake with the GDB side.
2. It registers pragma and pre-genericize callbacks, then auto-registers one RPC callback per method listed in `gcc-c-fe.def`.
3. During parsing of user expressions, the pragma hook installs `plugin_binding_oracle`, allowing unresolved identifiers to be bounced back to GDB through `cc1_plugin::call`.
4. RPC handlers build GCC `tree` nodes, preserve them in the plugin context, and update address and binding state as needed.
5. Immediately before genericization, `rewrite_decls_to_addresses` walks the saved tree and rewrites eligible declarations to `*(TYPE *)ADDR` forms using cached or oracle-supplied addresses.

## Dependencies
- Deeply tied to GCC C front-end internals: declarations, layouts, trees, pragmas, symbol tables, and diagnostics.
- Depends on shared libcc1 transport/context pieces from `callbacks.hh`, `connection.hh`, `marshall.hh`, `rpc.hh`, and `context.hh`.
- Uses the generated/public API description in `gcc-c-interface.h` and `gcc-c-fe.def`.

## Integration Points
- Paired with `libcc1.cc`, which provides the GDB-side transport and callback implementations.
- Uses `context.cc` startup and GC management.
- Contributes most of the concrete implementation behind the remote C front-end API exported to GDB.

## Risks
- The file is tightly coupled to GCC internal tree and binding semantics; upstream GCC internal changes can break it even if public libcc1 headers stay stable.
- Address rewriting depends on correct oracle responses and careful tree walking; wrong rewrites can silently miscompile user expressions.
- Many RPC methods return tree handles encoded as integers, so misuse of preserved state or lifetime bugs can become hard-to-debug runtime failures.

## Test/Build Signals
- Strong build signal: any GCC internal API drift typically fails compilation here quickly because the file is broad and front-end-specific.
- Runtime signal: user-expression compilation, synthetic declaration binding, and address substitution all exercise this file.
- `plugin_init` registration through `gcc-c-fe.def` is a key smoke-test surface; missing or mismatched handlers break remote C operations immediately.
