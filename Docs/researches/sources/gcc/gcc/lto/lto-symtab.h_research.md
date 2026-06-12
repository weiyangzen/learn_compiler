# Research: sources/gcc/gcc/lto/lto-symtab.h

## Purpose
`lto-symtab.h` exposes the small public surface of LTO symbol merging and defines the inline marker protocol used to remember which declaration prevailed after duplicate-symbol resolution.

## Important APIs/Data Structures
- `lto_symtab_merge_decls()`: declaration-level merge and mismatch-diagnostic pass.
- `lto_symtab_merge_symbols()`: graph/object-level merge pass that rewrites cgraph and varpool nodes.
- `lto_symtab_prevailing_decl(tree decl)`: query helper that returns the prevailing decl for a symbol, including the virtual-decl fallback path.
- `lto_symtab_prevailing_virtual_decl(tree decl)`: external hook for virtual-table-like declarations without ordinary symtab coverage.
- `lto_symtab_prevail_decl(tree prevailing, tree decl)`: inline helper that records a prevailing mapping.

The key data-structure trick is that the header reuses existing `tree` fields as temporary markers:
- `DECL_LANG_FLAG_0(decl)` becomes the "this decl was superseded" bit.
- `DECL_CHAIN(decl)` stores the prevailing declaration pointer.

## Control Flow
The intended sequence is:
1. Resolution code decides which decl should prevail.
2. `lto_symtab_prevail_decl` marks the losing declaration by storing the winner in `DECL_CHAIN`.
3. Later code calls `lto_symtab_prevailing_decl` to canonicalize a decl before merging symbols or consulting virtual declarations.
4. If a public/external virtual declaration has no direct symtab node, `lto_symtab_prevailing_decl` falls back to `lto_symtab_prevailing_virtual_decl`.

The header's logic is intentionally inline because callers use it frequently while walking symbol chains.

## Dependencies
- GCC `tree` representation and declaration macros.
- `symtab_node::get` to detect whether a public/external virtual declaration already has a symbol-table node.
- The full merge implementation in `lto-symtab.cc`.

## Integration Points
- `lto-symtab.cc` uses this marker protocol to separate declaration resolution from later node replacement.
- Any later LTO code that wants the canonical declaration can query through `lto_symtab_prevailing_decl` instead of manually checking marker bits.
- The virtual-decl fallback keeps declaration merging aligned with symbol merging even for declarations outside the normal symtab path.

## Risks
- The marker scheme relies on two repurposed fields remaining safe to overwrite until duplicate declarations disappear from the IL. If another subsystem assumes their original meaning during that window, corruption follows.
- `lto_symtab_prevail_decl` assumes the loser is public or external and not already marked; misuse will trip assertions in checking builds but could be dangerous in non-checking configurations.
- The virtual fallback path depends on absence of a symtab node to decide behavior, so ordering with node creation matters.

## Test/Build Signals
- The inline helpers use `gcc_checking_assert` and `gcc_assert`, so incorrect marker usage is expected to fail in checking builds.
- Since this header controls canonical-decl lookup, many merge/link regressions would surface as downstream symbol-table inconsistencies rather than direct header-local failures.
- The exported function set is small and stable, which makes compile-time breakage a strong signal if the merge protocol changes.
