# Research: sources/gcc/libcc1/libcc1.cc

## Purpose
This file implements the GDB-side C front-end bridge library. It instantiates the generic GDB plugin context for C, exposes the public `gcc_c_fe_context` entrypoint, and registers callback adapters that let the GCC plugin query GDB for bindings and symbol addresses.

## Important APIs/Data Structures
- Concrete context type `struct libcc1 : base_gdb_plugin<gcc_c_context>`.
- Callback adapters:
  - `c_call_binding_oracle`
  - `c_call_symbol_address`
- Context callback registration function `set_callbacks`.
- Static exported vtable `c_vtable` built from `gcc-c-fe.def` via `cc1_plugin::rpc`.
- Public entrypoint `gcc_c_fe_context(...)`.

## Control Flow
1. `gcc_c_fe_context` validates requested base API and C front-end API versions.
2. On success it allocates `libcc1`, whose base constructor sets up the generic vtable and compiler-launch support.
3. The caller later installs GDB-side callbacks via `set_callbacks`.
4. Before compilation, `add_callbacks` registers RPC handlers named `binding_oracle` and `address_oracle` on the transport connection.
5. During plugin execution, incoming RPC queries are forwarded through the anonymous-namespace wrappers back to the user-supplied GDB callbacks.

## Dependencies
- Depends on `gdbctx.hh` for launch and RPC mechanics.
- Uses `marshall.hh`, `rpc.hh`, `names.hh`, `compiler.hh`, and GCC C public interface headers.
- The method table is generated from `gcc-c-fe.def`, so API surface is partly declarative.

## Integration Points
- This is the main GDB-facing implementation paired with `libcc1plugin.cc`.
- `binding_oracle` lets the plugin ask GDB to resolve unknown identifiers.
- `address_oracle` lets the plugin materialize absolute addresses for external objects during expression compilation.

## Risks
- The exported entrypoint rejects unknown API versions outright, so version skew between GDB and the library is fatal.
- Callback pointers are stored raw and assumed valid for the lifetime of the context.
- The RPC method table depends on exact agreement with plugin-side callback registration names and signatures.

## Test/Build Signals
- Build signal: this file must compile against the public GCC C front-end API and the generated name table.
- Integration signal: all GDB-driven C expression compilation starts at `gcc_c_fe_context`.
- Callback failures or missing address/binding support surface as runtime RPC failures here and in the paired plugin.
