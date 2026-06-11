# Research: sources/binutils-gdb/gdb/cp-abi.c

Source group: `group-000293-5109097726ec`
Grouped report: `Docs/researches/groups/group-000293-5109097726ec_research.md`

## `sources/binutils-gdb/gdb/cp-abi.c`
Purpose: registry and dispatch layer for C++ ABI-specific operations. It provides a stable front door for constructor/destructor recognition, RTTI, vtable printing, method pointers, and ABI-sensitive object inspection.

Important symbols/configuration:
- Global state: `current_cp_abi`, `auto_cp_abi`, fixed-size `cp_abis[CP_ABI_MAX]`, `num_cp_abis`.
- Most exported functions are dispatch stubs that call the current ABI hook and error if the hook is required but absent, e.g. `is_constructor_name`, `baseclass_offset`, `cplus_print_vtable`, `cplus_typeid`.
- `baseclass_offset()` specially translates `NOT_AVAILABLE_ERROR` into a clearer incomplete-object message.
- `register_cp_abi()`, `find_cp_abi()`, `switch_to_cp_abi()`, `set_cp_abi_as_auto_default()` manage ABI registration/selection.
- CLI integration: `set cp-abi`, `show cp-abi`, completer, and ABI listing.

Dependencies:
- `cp_abi_ops` from `cp-abi.h`, value/type APIs, UI output, CLI command infrastructure, and GDB exception handling.

Integration role:
- Central indirection point for all ABI-sensitive C++ behavior elsewhere in GDB.
- Startup registers `"auto"` and selects it in `INIT_GDB_FILE(cp_abi)`; concrete ABI providers are expected to register later.

Risks:
- `CP_ABI_MAX` is a hard ceiling with `internal_error` on overflow.
- The completer caches ABI names only once; late ABI registrations after first completion would not refresh that array.
- `current_cp_abi` is copied by value, so updates to registered ABI structs do not propagate unless reselected.

Study notes:
- The file is intentionally thin: the important work is in ABI hook implementations, not here.
- `"auto"` is implemented as a copied ABI descriptor with rewritten metadata, not as a separate dynamic policy layer.
