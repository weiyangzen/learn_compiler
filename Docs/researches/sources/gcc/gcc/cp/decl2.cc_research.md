# Research: sources/gcc/gcc/cp/decl2.cc

## Purpose

`decl2.cc` is one of the main GCC C++ frontend declaration-processing implementation units. It mixes early semantic helpers for building and adjusting declarations with late translation-unit finalization logic that decides what declarations, aliases, static initializers, destructors, wrappers, and diagnostics must actually be emitted after parsing completes.

## Important APIs/Data Structures

The file owns several long-lived GTY-managed worklists and maps that drive deferred output:

- `pending_statics`: static data members and related variables that may need emission after class parsing finishes.
- `deferred_fns`: inline or vague-linkage functions whose out-of-line bodies may need synthesis or emission later.
- `no_linkage_decls`: declarations that use types with no linkage and must be rechecked or diagnosed at end of TU.
- `mangling_aliases`: alternating `(decl, identifier)` pairs for ABI-compatibility aliases that are deferred until mangled names settle.
- `mangled_decls`: a hash table keyed by `DECL_ASSEMBLER_NAME_RAW` to detect mangling collisions and alias conflicts.
- `static_init_fini_fns[4]`: priority maps for host/device and init/fini constructor buckets.
- `at_eof`: phase flag for end-of-file processing, with distinct values for parsing complete, templates complete, and frontend complete.

Important exported helpers near the front of the file include `build_memfn_type`, `change_return_type`, `cp_build_parm_decl`, `build_artificial_parm`, `maybe_retrofit_in_chrg`, `grokclassfn`, and `grok_array_decl`. These APIs build or mutate frontend `tree` nodes for methods, parameters, synthetic constructor/destructor parameters, member functions, and array subscripting expressions.

The file also exports declaration-state APIs such as `note_vague_linkage_fn`, `note_vague_linkage_variable`, `finish_static_data_member_decl`, `record_mangling`, `overwrite_mangling`, `generate_mangling_aliases`, `no_linkage_error`, `possibly_inlined_p`, `maybe_instantiate_decl`, `mark_single_function`, `mark_used`, `fn_being_defined`, and `fn_template_being_defined`.

## Control Flow

The front half of the file handles declaration construction and adjustment. For example, `build_memfn_type` and `change_return_type` rebuild function or method types while preserving attributes and C++ qualifiers. `cp_build_parm_decl` and `build_artificial_parm` attach frontend-specific parameter metadata. `maybe_retrofit_in_chrg` mutates constructor/destructor signatures to add synthetic VTT and in-charge parameters when virtual bases require them, and `grokclassfn` applies member-function-specific language and destructor handling.

Usage tracking and deferred instantiation form the next major control layer. `mark_used` is the key entry point: it marks declarations as used, diagnoses deleted or unavailable entities, instantiates deduced-return or template-backed declarations when necessary, records ODR use, queues no-linkage checks, remembers undefined inline functions via `note_vague_linkage_fn`, and may synthesize defaulted methods immediately for better diagnostics. This function is the bridge from expression semantics into declaration emission policy.

Mangling bookkeeping is another self-contained pipeline. `record_mangling` inserts a declaration into `mangled_decls`, reports conflicts when requested, and neutralizes implicit aliases if a real declaration later claims the same mangled name. `note_mangling_alias` either emits an alias immediately or enqueues it in `mangling_aliases`; `generate_mangling_aliases` drains that queue after parsing has stabilized symbol names.

The dominant end-of-file flow is `c_parse_final_cleanups`. It sets `at_eof = 1`, rejects malformed parser state, handles PCH output specially, switches timing phases, processes same-body aliases, optionally dumps Ada specs, and then enters a retry loop. Each pass may instantiate pending templates, emit contract wrappers, emit vtables, emit `type_info` variables, process static aggregates, partition and emit partial init/fini helpers by priority and OpenMP target, handle TLS init, revisit deferred functions, wrap up namespace globals, and hand pending statics to the backend. Any of those steps can enqueue more work, so the loop repeats until no stage requests reconsideration.

After the retry loop, the function performs final-phase actions in a fixed order: finish contract wrappers, set `at_eof = 2`, finalize module processing, lower variable initializers via `cplus_expand_constant`, emit deferred mangling aliases, warn about used-but-undefined inline functions, diagnose `no_linkage_decls`, check sized delete pairs, normalize init lists for constructor generation, process immediate-escalating functions, emit Objective-C++ and module init stubs, generate final ctor/dtor functions for all priority maps, finish modules, apply pending weak pragmas, run vtable verification hooks, perform deferred noexcept checks, finalize constexpr state, dump the whole TU if requested, report statistics, and finally set `at_eof = 3`.

`cxx_post_compilation_parsing_cleanups` is a smaller tail phase used after compilation proper, mainly for late vtable-verification setup and checking-only validation.

## Dependencies

`decl2.cc` depends on a wide slice of the GCC C++ frontend and several shared middle-end services. Frontend dependencies include `cp-tree.h`, `decl.h`, `c-family/c-common.h`, pragma/ObjC hooks, contracts support, template and tree helpers, diagnostics, and constant-evaluation utilities.

It also integrates directly with backend-facing symbol and emission infrastructure through `cgraph.h`, `varasm.h`, `stor-layout.h`, `varpool_node`, `symtab_node`, and constructor/destructor emission helpers. `timevar.h` exposes explicit compile-phase accounting, and GTY-managed vectors and hash tables support persistent state across the entire translation unit.

Module handling, OpenMP offload handling, Ada-spec dumping, ASan support, vtable verification, and dump infrastructure are all visible through the include list and the end-of-file pipeline, showing that this file sits at a crossroads of many optional frontend features.

## Integration Points

This file is tightly integrated with parser and semantic code that create or reference declarations. `mark_used` is called from expression-resolution paths, `finish_static_data_member_decl` from class-member declaration handling, and the type-building helpers from declaration construction code.

It is also the C++ frontend’s handoff point to the backend for many late-emission decisions. Deferred functions and variables are only made concrete here once template instantiation, visibility, comdat, and ODR-use information are available.

Within the listed sources, `decl2.cc` consumes `decl.h`’s declarator-processing interface and shares tree visualization concerns with `dump.cc` by optionally calling `dump_tu`, which uses the dump framework to serialize the final namespace tree.

External subsystems such as modules, OpenMP, Objective-C++, contracts, exception/noexcept checking, and vtable verification all plug into the cleanup pipeline, so regressions here can have cross-feature fallout even when declaration parsing itself looks correct.

## Risks

The biggest risk is phase ordering. `c_parse_final_cleanups` intentionally loops because many actions cause more declarations to become necessary. Bugs in the retry conditions or queue maintenance can lead to missing emission, duplicate emission, or state that only works when declarations appear in a specific order.

The file also relies on several mutable global worklists. Incorrect insertion or failure to clear/neutralize an entry can leak stale state across phases, especially in mangling alias generation and deferred function handling.

ABI-related logic is another sensitive area. `record_mangling`, alias generation, visibility decisions, and init/fini priority partitioning all affect externally observable symbols. Small mistakes here can compile cleanly but produce linker conflicts or runtime initialization-order bugs.

Diagnostics are intertwined with semantic side effects. `mark_used` both reports errors and triggers synthesis/instantiation, so a change meant to affect warnings can also perturb whether bodies are generated eagerly or deferred, which makes this file prone to subtle regressions.

## Test/Build Signals

`decl2.cc` contains many `gcc_assert` and `gcc_checking_assert` checks around phase assumptions and symbol-table invariants, which makes GCC checking builds important for this unit.

The explicit `timevar_stop/start` transitions and the deferred-work retry loop are strong build signals that this file is on the hot path for whole-TU C++ compilation, not just niche declarations.

Behavioral test signals should include inline-definition diagnostics, static initialization/destruction ordering, mangling compatibility, template instantiation timing, module finalization, OpenMP TLS/init generation, and warnings such as `-Wsized-deallocation`.

The file ends with `#include "gt-cp-decl2.h"`, confirming that its persistent vectors, maps, and hash tables participate in GCC’s GTY garbage-collection metadata generation and are expected to survive across complex frontend phases.
