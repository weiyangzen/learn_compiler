# Research: sources/gcc/gcc/m2/mc-boot/Gkeyc.cc

## Purpose

`Gkeyc.cc` implements the bootstrap compiler's C/C++ name-conflict manager and emitted-header dependency tracker. It maintains scope-local symbol reservations for generated names while also recording which helper headers, macros, and runtime declarations must be emitted into generated C/C++ output.

## Important APIs/data structures

- `struct keyc__T1_r`
  - Represents one name scope with `decl_node scoped`, a `symbolKey_symbolTree symbols`, and a `next` pointer for the scope stack.
- Global state
  - `stack`, `freeList`, `keywords`, and `macros` hold scope and reserved-name tables.
  - Many `seen*` booleans record whether generated code referenced specific runtime facilities such as `malloc`, `NULL`, `M2RTS`, `size_t`, `complex`, or GCC-specific types.
- Public use-marking APIs
  - `keyc_useGccTree`, `keyc_useGccLocation`, `keyc_useUnistd`, `keyc_useThrow`, `keyc_useStorage`, `keyc_useFree`, `keyc_useMalloc`, `keyc_useProc`, `keyc_useTrue`, `keyc_useFalse`, `keyc_useNull`, `keyc_useMemcpy`, and the remaining `seen*` setters.
- Emission APIs
  - `keyc_genDefs` prints required includes/typedefs/macros into a `mcPretty_pretty` stream.
  - `keyc_genConfigSystem` emits GCC `config.h`/`system.h` includes when that mode is enabled.
- Name-mangling APIs
  - `keyc_enterScope`, `keyc_leaveScope`, `keyc_cname`, `keyc_cnamen`, `keyc_cp`.

## Control flow

The implementation runs in two intertwined tracks:

1. Initialization
   - `_M2_keyc_init` calls `init`, which resets all `seen*` flags and populates `keywords` and `macros` trees.
2. During code generation or AST traversal
   - Callers mark features as used via `keyc_use*`.
   - Scope-sensitive code enters/leaves scopes with `keyc_enterScope` and `keyc_leaveScope`.
   - `keyc_cname`/`keyc_cnamen` test for clashes against reserved words, reserved macros, and optionally the current scope, then try three mangle strategies: append `_`, prepend `_`, or repeatedly append `_` until unique.
3. During output emission
   - `keyc_genDefs` checks the `seen*` flags and emits only the required includes, typedefs, and compatibility macros.
   - GCC-specific config/system includes are emitted once through `checkGccConfigSystem`, with optional `gcc-consolidation.h` when tree or location types were used.

The implementation is intentionally incremental: generated code records needs first, then prints the dependency set later.

## Dependencies

- `GmcPretty.h`
  - Emission target for generated include/typedef text.
- `GDynamicStrings.h`, `GnameKey.h`, `GsymbolKey.h`
  - Required for interned names, string mangling, and symbol-tree lookups.
- `Gdecl.h`
  - Scope entries are tied back to compiler declaration nodes.
- `GmcOptions.h`
  - Controls GCC header mode, bool usage, and header prefixing.
- `GStorage.h`, `GM2RTS.h`, `Gmcrts.h`
  - Used for allocation and fatal halts.

## Integration points

- The code generator that writes C/C++ declarations must call `keyc_use*` whenever it emits a runtime construct needing a host header or helper typedef.
- Any AST walker that creates local C names must coordinate through `keyc_enterScope` and `keyc_cname`/`keyc_cnamen`.
- `decl_node` scopes and `mcPretty_pretty` output streams connect this module directly to both the semantic tree and the pretty-printer backend.

## Risks

- The module is entirely global-state driven; forgetting to mark a feature with `keyc_use*` will silently omit required includes from generated output.
- `keyc_leaveScope` halts if the expected scope node does not match the stack top, so caller ordering must stay exact.
- The `freeList` reuse path exists, but `leaveScope` does not currently return nodes to it; if that is intentional it is harmless, otherwise it suggests dead pooling logic.
- The reserved macro/keyword lists are hand-maintained and may lag newer C++ or GCC surface changes.

## Test/build signals

- Generated code that successfully compiles under both plain host headers and GCC `config.h`/`system.h` mode is the main integration signal.
- Name-mangling tests should cover clashes with C keywords, runtime macros like `FILE` or `free`, and same-scope duplicates.
- C++ builds are a specific signal because `keyc_cp`, `fixNullPointerConst`, and `complex`/`throw` handling add extra reserved words and compatibility output.
