# Research: sources/gcc/gcc/lto/lto-symtab.cc

## Purpose
`lto-symtab.cc` resolves duplicate symbols across merged LTO inputs, chooses prevailing declarations, diagnoses type/ODR mismatches, and rewrites the callgraph/varpool so later IPA and code generation operate on a consistent single-symbol view.

## Important APIs/Data Structures
- Public entry points:
  - `lto_symtab_merge_decls`
  - `lto_symtab_merge_symbols`
  - `lto_symtab_prevailing_virtual_decl`
- Replacement helpers:
  - `lto_cgraph_replace_node`
  - `lto_varpool_replace_node`
- Resolution and compatibility helpers:
  - `warn_type_compatibility_p`
  - `lto_symtab_merge`
  - `lto_symtab_resolve_replaceable_p`
  - `lto_symtab_symbol_p`
  - `lto_symtab_resolve_can_prevail_p`
  - `lto_symtab_resolve_symbols`
  - `lto_symtab_merge_p`
- Core working structures are inherited from GCC's global symbol table:
  - `symtab_node` chains linked by `next_sharing_asm_name` / `previous_sharing_asm_name`
  - `cgraph_node` and `varpool_node`
  - LTO resolution states such as `LDPR_PREVAILING_DEF`, `LDPR_PREEMPTED_REG`, and related plugin outcomes

## Control Flow
The file runs in two passes.

`lto_symtab_merge_decls` is the declaration pass. It initializes the assembler-name hash, walks only the heads of same-asm-name chains, resolves a prevailing symbol either from linker-plugin resolutions or GCC heuristics, diagnoses impossible redeclarations, and then marks non-prevailing declarations with the helper contract from `lto-symtab.h`. Compatibility checks deliberately cover function signatures, array sizing rules, TBAA alias sets, alignment, builtins, and selected attributes such as `error`, `warning`, and `noreturn`.

`lto_symtab_merge_symbols` is the graph/object pass. It uses the earlier prevailing-decl markings to physically rewrite the symbol graph: duplicate cgraph nodes are redirected, varpool nodes are replaced, aliases are re-resolved, preempted IR definitions can be downgraded to externals, and a few non-standard merge cases are repaired afterward for builtins, hard-register vars, abstract functions, and weakrefs.

`lto_symtab_prevailing_virtual_decl` is a side path for virtual tables and related declarations that matter even when no ordinary symtab node exists. It looks up other declarations by asm name, merges minimal declaration state, and marks the chosen prevailing decl.

## Dependencies
- GCC callgraph and varpool machinery from `cgraph.h`.
- Tree/type compatibility logic, alias analysis, builtins, and attributes.
- LTO resolution metadata from the linker-plugin path and `symtab_node::resolution`.
- Prevailing-decl marker helpers declared in `lto-symtab.h`.
- Diagnostics and dump infrastructure through `dump_file`, `warning_at`, `inform`, `error_at`, and `fatal_error`.

## Integration Points
- `read_cgraph_and_symbols` and surrounding LTO import code build the duplicate symbol chains that this file resolves.
- Later partitioning and IPA passes depend on the merged graph shape, so this file effectively normalizes the whole LTO unit before optimization.
- Attribute, type, and TLS compatibility outcomes here influence whether later passes see a true merged definition, a transparent alias, or an externalized/preempted symbol.
- `lto-partition.cc` depends on the post-merge symbol table to make visibility and partitioning decisions on a deduplicated graph.

## Risks
- The file intentionally accepts some cross-language looseness while still warning on type/ODR mismatches. That balancing act is fragile: too strict breaks valid mixed-language programs, too loose risks silent misoptimization.
- It repoints live callgraph edges and references. A mistake in replacement order can leave dangling bodies, duplicate hooks, or inconsistent alias state.
- TLS-model reconciliation has explicit allowed transitions and emits diagnostics on the rest; target-specific TLS subtleties are a high-risk edge.
- Preempted-symbol handling can strip bodies or aliases based on availability and linker resolution. If those states are wrong, later IPA assumptions become invalid.

## Test/Build Signals
- The file emits explicit diagnostics for `-Wodr` and `-Wlto-type-mismatch`, so LTO tests that assert warnings are directly tied to this logic.
- `fatal_error` on multiple prevailing definitions is a hard correctness gate visible in failing links.
- `dump_file` traces around merge decisions are extensive, indicating dump-based debugging is an expected validation path.
- Numerous assertions, especially around symbol kinds and alias assumptions, signal that checking builds are important for catching bad merge states early.
