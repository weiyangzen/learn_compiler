# Research: sources/gcc/gcc/multiple_target.cc

## Purpose
This file implements GCC's interprocedural pass for function multi-versioning based on `target_clones`, `target`, and `target_version` attributes. It expands annotated declarations into versioned clones, creates or aliases a dispatcher symbol, rewrites callers and address-taken references to the dispatcher, and opportunistically redirects calls to a specific clone when the caller's target constraints make the choice provable.

## Important APIs/Data Structures
- `replace_function_decl`: GIMPLE/tree walker callback that replaces direct references to an old `FUNCTION_DECL` with the dispatcher resolver declaration.
- `create_dispatcher_calls`: central redirection routine. It validates target support for `ifunc`-style dispatch, creates resolver bodies or aliases, redirects callgraph edges, and rewrites IPA references.
- `create_target_clone`: helper that creates a new cgraph version either by cloning a body (`create_version_clone_with_body`) or synthesizing a declaration clone.
- `expand_target_clones`: parses `target_clones`, validates defaults and legality, converts the original node into the default version when needed, and creates non-default clone nodes with mangled assembler names.
- `redirect_to_specific_clone`: optimization that rewrites calls from one FMV function to a callee clone when target priority comparisons prove the dispatcher would always choose the same implementation.
- `ipa_target_clone`: pass driver for early/late phases.
- Callgraph/versioning structures: `cgraph_node`, `cgraph_edge`, `cgraph_function_version_info`, `ipa_ref`, and symbol-table helpers are the core data model.

## Control Flow
The pass is exposed as `pass_target_clone`, a `simple_ipa_opt_pass` whose `execute()` calls `ipa_target_clone(early_p)`. The driver runs in two modes. In the early stage it handles complex FMV sets that must be expanded before other IPA optimizations; in the late stage it handles simple `target_clones` cases and dispatcher creation that can be deferred safely.

`expand_target_clones()` is responsible for turning one annotated declaration into a version set. It parses clone strings, checks for unsupported configurations such as multiple defaults, missing defaults in FMV-target mode, empty attributes, aliases, or non-versionable definitions, then either rewrites the original node into the default version or removes it when there is no default. Each remaining attribute becomes a clone node with updated attributes, version metadata, and target-specific mangled assembler naming.

After expansion, `create_dispatcher_calls()` builds the externally visible dispatch point. In simple target-version cases it can avoid a resolver and instead alias the dispatched symbol directly to the default implementation. Otherwise it calls target hooks to obtain the dispatcher declaration and optionally generate resolver bodies, then redirects all callers and address/alias references from the original node to the dispatcher node. Address-taken references are rewritten in trees or GIMPLE by walking the referring object and swapping `FUNCTION_DECL`s.

The final phase, `redirect_to_specific_clone()`, scans callees of FMV functions and bypasses dispatcher calls when version-priority reasoning proves a specific callee clone must be selected for the caller's target context. This keeps the externally visible dispatcher model intact while reducing runtime dispatch overhead inside known-version code.

## Dependencies
- IPA/callgraph infrastructure: `cgraph.h`, `ipa_ref`, `symtab_node`, varpool integration.
- Tree and GIMPLE mutation: `tree.h`, `gimple.h`, `gimple-iterator.h`, `gimple-walk.h`, `tree-inline.h`.
- Attribute handling and diagnostics: `attribs.h`, `diagnostic-core.h`, `pretty-print.h`, `intl.h`.
- Target hooks: `target.h` provides resolver-generation, assembler-name mangling, target comparison, and `ifunc` capability checks.
- Pass framework: `tree-pass.h`.

## Integration Points
- Runs as IPA pass `targetclone`, with required properties `PROP_ssa | PROP_cfg` and finish action `TODO_update_ssa`.
- Depends on frontend-produced attributes and on backend support for function multiversioning hooks. Without target support for `ifunc` or dispatcher generation, it emits diagnostics instead of transforming code.
- Rewrites both callgraph edges and non-call references, so it sits at the boundary between IPA analysis, GIMPLE bodies, and symbol-table state.
- Interacts with COMDAT grouping, alias resolution, visibility/locality flags, and assembler names, so it affects linkage behavior as well as optimization.

## Risks
- Symbol and linkage handling is delicate. Incorrect alias setup, mangling, or COMDAT updates could create ODR or linker-visible breakage rather than local optimization bugs.
- The pass mutates references in both GIMPLE and tree initializers. Missing one address-taken case would leave stale references to pre-dispatch symbols.
- Early/late phase separation is semantic, not just performance-related. Expanding too late or dispatching too early could invalidate previous IPA assumptions about body identity.
- Clone redirection uses target-provided version ordering predicates. If those predicates are incomplete or inconsistent, calls may bypass the dispatcher incorrectly.

## Test/Build Signals
- `pass_target_clone::gate` disables execution after prior compilation errors to avoid pass-property verification failures.
- Diagnostics are explicit for unsupported `ifunc`, missing defaults, multiple defaults, illegal aliases, and unversionable functions; these are the main functional signals for negative tests.
- Because the pass finishes with `TODO_update_ssa`, SSA-sensitive tests should expect IR rewrites after dispatcher/address-reference replacement.
- Target-specific FMV tests need to cover both `TARGET_HAS_FMV_TARGET_ATTRIBUTE` and `target_version` semantics, since the file contains separate control paths for them.
