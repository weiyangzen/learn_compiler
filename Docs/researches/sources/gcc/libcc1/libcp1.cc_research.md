# Research: sources/gcc/libcc1/libcp1.cc

## Purpose
This file implements the GDB-side C++ front-end bridge library. It mirrors `libcc1.cc` but adds C++-specific callbacks for scope entry/exit in addition to binding and address lookup.

## Important APIs/Data Structures
- Concrete context type `struct libcp1 : base_gdb_plugin<gcc_cp_context>`.
- Callback adapters:
  - `cp_call_binding_oracle`
  - `cp_call_symbol_address`
  - `cp_call_enter_scope`
  - `cp_call_leave_scope`
- Context callback registration function `set_callbacks`.
- Static exported vtable `cp_vtable` built from `gcc-cp-fe.def`.
- Public entrypoint `gcc_cp_fe_context(...)`.

## Control Flow
1. `gcc_cp_fe_context` validates requested API versions and constructs a `libcp1` instance.
2. The client configures callback pointers through `set_callbacks`.
3. `add_callbacks` registers four named RPC callbacks on the connection before compilation begins.
4. During plugin execution, those callbacks let the plugin query GDB for bindings and addresses and ask GDB to switch expression scopes.
5. The generic compile path from `base_gdb_plugin` then launches the C++ compiler with `libcp1plugin`.

## Dependencies
- Depends on `gdbctx.hh`, `marshall-cp.hh`, `rpc.hh`, `names.hh`, and C++ public GCC interface headers.
- Uses `gcc-cp-fe.def` to generate RPC vtable entries.
- Shares compiler-launch and transport infrastructure with the C bridge.

## Integration Points
- Paired with `libcp1plugin.cc` on the GCC plugin side.
- Extends the base GDB bridge with scope-management callbacks needed by C++ name lookup and `this` handling.
- Serves as the public factory used by GDB to obtain a C++ front-end context.

## Risks
- API version support is narrower than the C bridge in this snapshot: only `GCC_CP_FE_VERSION_0` is accepted.
- Raw callback pointers are assumed valid and non-null when the plugin invokes them.
- Scope callback ordering must match the complex plugin-side push/pop logic or the two processes will diverge.

## Test/Build Signals
- Build signal: this file depends on the C++-specific marshalling layer and generated API definition.
- Integration signal: all libcp1-based C++ user-expression compilations start here.
- Failures in scope handoff, address lookup, or binding resolution surface through these registered callbacks.
