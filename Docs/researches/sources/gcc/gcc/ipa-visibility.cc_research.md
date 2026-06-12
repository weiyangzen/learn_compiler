# Research: sources/gcc/gcc/ipa-visibility.cc

## Purpose
This file implements GCC's IPA visibility passes. Its job is to decide which functions and variables are externally visible, which can be localized, when COMDAT and weak semantics can be simplified, when local aliases should replace interposable references, and how virtual tables and weak references should be rewritten after those decisions.

## Important APIs/Data Structures
The core predicates and entry points are:

- `cgraph_node::local_p`
- `cgraph_externally_visible_p`
- `varpool_node::externally_visible_p`
- `function_and_variable_visibility`
- `whole_program_function_and_variable_visibility`

Important helpers include:

- `non_local_p` for rejecting local-callable status
- `comdat_can_be_unshared_p` and `comdat_can_be_unshared_p_1`
- `can_replace_by_local_alias` and `can_replace_by_local_alias_in_vtable`
- `update_visibility_by_resolution_info`
- `optimize_weakref`
- `localize_node`
- `update_vtable_references`

The file also defines two pass objects:

- `pass_ipa_function_and_variable_visibility`, a simple IPA pass run early
- `pass_ipa_whole_program_visibility`, a proper IPA pass for whole-program/LTO decisions

## Control Flow
The main pipeline lives in `function_and_variable_visibility`.

It starts by optionally redirecting recursive direct calls to a noninterposable alias when the target is interposable but aliasing support allows a cheaper local reference.

It then walks all functions to:

- strip meaningless flags from declarations that are external or not real definitions
- normalize frontend oddities around COMDAT state
- classify external visibility with `cgraph_externally_visible_p`
- localize non-visible definitions with `localize_node`
- propagate thunk visibility from their targets
- apply linker-resolution-driven COMDAT and weak rewrites
- optimize weakrefs into static aliases or transparent aliases where safe

After that, it revisits defined functions to compute `node->local` and to redirect remaining direct callers to noninterposable aliases when the callee is safe to bind locally.

Variable handling follows a parallel structure: it canonicalizes `DECL_COMMON`, optimizes weakrefs, computes external visibility with `varpool_node::externally_visible_p`, localizes eligible definitions, applies linker resolution, and, for vtables, rewrites initializer references so entries point at local aliases when possible. The vtable rewrite uses `walk_tree`, then rebuilds recorded references from the modified initializer.

Finally, once symbol visibility is stable and `symtab->state >= IPA_SSA`, the pass upgrades TLS access models for remaining referenced TLS variables and emits dump summaries of local and externally visible entities.

The two pass wrappers differ only in scheduling and phase policy: the simple early pass ignores LTO whole-program behavior when `flag_lto` is set, while the IPA whole-program pass reruns the logic in the later whole-program stage and then triggers `ipa_discover_variable_flags`.

## Dependencies
The file depends on:

- `cgraph`, `varpool_node`, and alias/reference infrastructure
- target alias support and visibility conventions from `varasm.h` and target hooks
- symbol attributes such as `externally_visible`, `noipa`, `dllexport`, and TLS model attributes
- linker-plugin resolution states such as `LDPR_PREVAILING_DEF_IRONLY`
- tree walking for vtable initializer rewriting

It also depends on utility APIs from `ipa-utils.h`, especially type-anonymous-namespace checks used during aliasing and visibility decisions.

## Integration Points
This file is a major integration point between frontend symbol properties and middle-end IPA assumptions. Its outputs feed:

- reachability and dead symbol removal
- devirtualization and inlining, via `local` and alias decisions
- dynamic-linking cost reductions, via noninterposable aliases
- LTO COMDAT and weak resolution handling
- TLS access-model tightening after visibility becomes precise

`whole_program_function_and_variable_visibility` also ties directly into `ipa_discover_variable_flags`, making this file a gateway to later variable flag refinement in `ipa.cc`.

## Risks
The semantic surface is large and target-sensitive. Incorrectly localizing a symbol can break ABI or dynamic-link semantics, while failing to localize leaves performance on the table.

COMDAT handling is especially fragile because the file may dissolve whole groups, partially localize hidden members, or convert definitions into externals based on linker resolution. Those decisions must remain consistent across an entire COMDAT group.

Weakref optimization is another delicate area. The file explicitly notes assembler-name and `.weakref` behavior as a reason to avoid some transformations, which means seemingly simple cleanups can be target- and toolchain-dependent.

The pass also mutates vtable initializers and redirects cgraph edges, so it must keep tree initializers, reference lists, and callgraph edges synchronized.

## Test/Build Signals
The file has strong built-in signals:

- many `gcc_assert` and `gcc_checking_assert` guards for COMDAT, thunk, and alias invariants
- pass metadata with `TODO_remove_functions` and `TODO_dump_symtab`, showing that symbol cleanup is expected immediately after the pass
- detailed `dump_file` output listing which functions and variables became local or externally visible

The best external validation points are LTO, COMDAT, weakref, TLS-model, and dynamic-linking regression tests. No standalone unit tests are embedded here.
