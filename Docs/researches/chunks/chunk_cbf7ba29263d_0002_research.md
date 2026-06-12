# Chunk Research: chunk_cbf7ba29263d_0002

Source: `sources/gcc/gcc/cp/module.cc`
Line range: 9928-19442

## Scope

This chunk covers the main C++ module serialization path for tree nodes,
merge keys, declaration definitions, dependency graph construction, cluster
I/O, module import metadata, namespace/binding/entity/pending tables, and the
first half of location-map and diagnostic-map serialization.

The chunk starts inside `trees_out::tree_value` after the initial node setup
has already begun, and ends inside `module_state::read_ordinary_maps`, so both
edges depend on adjacent chunks for complete function bodies.

## APIs And Responsibilities

### Tree Streaming

- `trees_out::tree_value(tree)` writes by-value, mostly non-mergeable tree
  nodes. It handles `TREE_BINFO` specially with merge information, artificial
  uncontexted `TYPE_DECL` plus its backing record/union type, and uncontexted
  `VAR_DECL` initializers.
- `trees_in::tree_value()` reconstructs the above nodes, inserts them into
  back-reference tables, deduplicates `TREE_BINFO` via owning type/index,
  finalizes static `VAR_DECL`s, rewrites lambda expression backrefs to the
  closure type's canonical lambda expression, and interns non-overflowing
  `INTEGER_CST`s.
- `trees_out::tree_node(tree)` is the central outbound dispatcher. It emits
  nulls/backrefs, TU-local placeholders, identifiers, `TREE_BINFO` references,
  enum constants by enumerator decl, types via `type_node`, decls via
  `decl_node`, template parameters via `tpl_parm_value`, or full by-value
  nodes.
- `trees_in::tree_node(bool is_use)` is the matching inbound dispatcher. It
  decodes `tree_tag` variants such as fixed nodes, identifiers, derived and
  variant types, tinfo decls, pointer-to-member-function types, NTTP objects,
  enum values/members, data members, binfos, vtables, thunks, constructor
  clones, entity-table references, and template-result references.
- Template parameter helpers `tpl_parms`, `tpl_parms_fini`, `tpl_header`, and
  `tpl_header` read/write template parameter levels, default arguments,
  constraints, and template-template-parameter contexts.
- Function parameter helpers `fn_parms_init` and `fn_parms_fini` stream skeleton
  `PARM_DECL`s, their values, contract pre/post functions, and map duplicate
  imported parameters onto existing declarations.

### Merge Keys And Duplicate Handling

- `key_local_type` encodes/decodes a function-local type's location using BFS
  block index and `BLOCK_VARS` type-decl index.
- `get_merge_kind` classifies declarations as named, unique, field, vtable,
  as-base, local friend, local type, keyed lambda, enum, partial, or template
  specialization merge cases.
- `decl_container` writes the originating template, then the logical container
  used by merge-key lookup.
- `key_mergeable` outbound writes location keys for mergeable declarations:
  specialization template/args/constraints, names, function parameter and
  return type signatures, constraints, coroutine discriminator, explicit object
  flags, field/vtable/friend indices, anonymous enum keys, keyed-decl indices,
  and partial-specialization template info.
- `key_mergeable` inbound rebuilds those keys and searches specialization
  tables, keyed tables, namespace binding vectors, function-local blocks, class
  bindings/fields/vtables/friends/as-base entries, and partial specialization
  lists for an existing declaration.
- `check_mergeable_decl` performs conservative overload/member matching inside
  a binding or class lookup result.
- `check_abi_tags` diagnoses ABI tag mismatches and normalizes imported attrs
  to the existing ABI tag set.
- `is_matching_decl` validates and merges a streamed duplicate with an existing
  declaration, including language linkage, function return and parameter types,
  noexcept propagation, deduced auto return propagation, implicit constexpr
  propagation, builtin replacement, inline/gnu_inline flags, external state,
  ABI tags, default template arguments, and default function arguments.
- Duplicate maps are managed through `find_duplicate`, `register_duplicate`,
  and `odr_duplicate`; bad duplicates can be marked elsewhere via
  `unmatched_duplicate`.

### Definition Streaming

- `has_definition` decides whether a function, type, variable, or concept has
  a definition worth streaming. Header modules force more definitions to be
  emitted because no separate TU will emit them.
- `write_function_def` / `read_function_def` serialize function result,
  initial block, saved tree, friend context, constexpr function body, codegen
  flags, source span, and coroutine transform/ramp relationships.
- `write_var_def` / `read_var_def` serialize variable/concept initializers and
  header-module dynamic initialization hooks for static/thread-local aggregate
  lists.
- `write_class_def` / `read_class_def` serialize class layout, fields, member
  vector, lambda expression, vbase metadata, pure virtuals, vcall indices, key
  method, primary/as-base binfo, vtables, friends, decl list, and thunks.
- `write_enum_def` / `read_enum_def` serialize enumerator lists and perform ODR
  comparison on duplicate enum definitions.
- `write_definition`, `mark_declaration`, and `read_definition` dispatch the
  above by declaration kind.
- `install_implicit_member` installs imported implicit special member functions
  into a class and clears corresponding lazy-special-member flags.

### Dependency Graph

- `depset::hash::{entity_slot,binding_slot,find_dependency,find_binding}` are
  table accessors.
- TU-local classification uses `is_tu_local_entity`, `has_tu_local_tmpl_arg`,
  `is_tu_local_value`, and `instantiating_tu_local_entity`.
- `make_dependency` creates or finds depsets, handles partial-specialization
  redirects, imported entity metadata, TU-local/exposure flags, pending flags,
  and GMF ADL binding synthesis.
- `add_dependency` wires graph edges, propagates TU-local reference/exposure
  flags, fixes using-enum relationships, tracks merge-key recursion, and
  revives unreached deps.
- `add_binding_entity` and `add_namespace_entities` discover module-purview
  namespace bindings and create binding depsets, using depsets, hidden binding
  flags, and TU-local placeholder deps.
- `add_partial_entities`, `add_class_entities`, `add_specializations`, and
  `add_deduction_guides` seed special dependency classes not necessarily found
  through plain namespace lookup.
- `add_dependent_adl_entities` records dependent ADL candidates encountered
  while walking template expressions and later performs lookup after tree
  walking.
- `find_dependencies` iteratively drains the worklist, walks each declaration
  with `trees_out`, writes definition dependencies, processes ADL/deduction
  guides/specialization reachability, and repeats when unreached deps become
  reached.
- `finalize_dependencies` sorts binding deps, diagnoses illegal TU-local
  exposures, and emits strict/non-strict TU-local warnings for templates and
  global-module references.

### Clustering And Module Sections

- Tarjan SCC logic lives in `depset::tarjan::connect` and
  `depset::hash::connect`, producing reverse topological dependency clusters
  with deterministic pre-sorting by `depset_cmp`.
- `sort_cluster` builds a key-order dependency table for mergeable decls inside
  one SCC and reorders merge keys so recursive merge-key dependencies have a
  usable cluster entry first.
- `write_cluster` serializes one SCC section. It assigns entity numbers, marks
  declarations for streaming, seeds imported/earlier-cluster references, writes
  bindings/declarations first, then definitions, and chooses a human-readable
  section name from a representative declaration.
- `read_cluster` loads one cluster section. It seeds imports, reads binding,
  declaration, and definition records, then performs deferred function
  post-processing and deferred array completion.
- `write_namespace` / `read_namespace` encode namespace references by import
  remap plus entity number.
- `write_namespaces` / `read_namespaces` serialize namespace hierarchy entries,
  visibility/export/purview/inline/deprecated flags, ABI tags on inline
  namespaces, and install imported namespaces into the entity array.
- `write_using_directives` / `read_using_directives` serialize module-purview
  using-directives.
- `write_bindings` / `read_bindings` serialize the binding-table index mapping
  namespace/name pairs to lazy cluster sections.
- `write_entities` / `read_entities` serialize the entity table used for lazy
  loading declarations and namespaces.
- `write_pendings` / `read_pendings` serialize pending-entity keys for
  specializations, members, and class completions that must be loaded before
  later template/class operations.

### Module State And Import Metadata

- `get_module_slot`, `get_primary`, `get_module(tree,...)`, and
  `get_module(const char *)` manage `module_state` lookup/creation, partition
  parentage, and parsing of module/header-unit names.
- `make_mapper` opens the external module mapper using `module_mapper_name` or
  `CXX_MODULE_MAPPER`.
- `recursive_lazy` and `module_state::check_circular_import` guard lazy-load
  recursion and self imports.
- `mangle_module`, `module_state::mangle`, and `mangle_module_fini` emit/reset
  module-name mangling substitutions.
- `write_readme` writes non-CRC README metadata: module kind, compiler/version,
  flat module name, source, dialect, extensions, cwd, repository, host, build
  time, and direct imports.
- `write_env` writes sorted environment variables.
- `write_imports` / `read_imports` serialize direct and indirect imports,
  import remaps, CRCs, filenames, imported-from locations, exportedness, and
  partition elision behavior.
- `write_partitions` / `read_partitions` serialize elided partition metadata
  for primary module interfaces.
- `module_state_config::get_dialect` builds the dialect/options string recorded
  in config metadata.

### Location And Diagnostic Maps

- `loc_spans::{init,maybe_propagate,open,close,ordinary,macro}` manages source
  location intervals for locations that should be emitted into a module.
- `ordinary_loc_of`, `module_for_ordinary_loc`, and `module_for_macro_loc`
  resolve ordinary/macro locations and imported module location ownership.
- `module_state::imported_from` finds the include/import point for a module map.
- `note_location` recursively records needed ordinary, macro, adhoc, and range
  locations for later pruning.
- `write_location` / `read_location` encode reserved, adhoc, local ordinary,
  local macro, imported ordinary, and imported macro locations.
- `write_init_maps`, `write_prepare_maps`, and `read_prepare_maps` allocate,
  prune, sort, merge, and reserve ordinary/macro location remap ranges.
- `write_ordinary_maps` begins `.olm` serialization for source filenames and
  ordinary map spans; its matching reader starts after this chunk boundary.
- `write_diagnostic_classification` / `read_diagnostic_classification`
  serialize `#pragma GCC diagnostic` classification history, excluding imported
  changes and adding a final pop when needed.
- `write_macro_maps` serializes macro maps and token source-location runs.

## Control Flow

Outbound module emission in this chunk generally follows:

1. Namespace/specialization/member discovery creates depsets via
   `make_dependency`, `add_namespace_entities`, `add_specializations`, and
   related seeders.
2. `find_dependencies` walks each depset with `trees_out`; tree traversal adds
   more deps and marks declarations/definitions.
3. `finalize_dependencies` checks TU-local exposure rules and sorts binding
   entries.
4. `connect` reduces the graph to SCCs; `sort_cluster` refines intra-cluster
   merge-key ordering.
5. `write_cluster` serializes declarations and definitions into cluster
   sections, while separate writers emit imports, partitions, namespaces,
   using-directives, bindings, entities, pendings, locations, diagnostics, and
   metadata.

Inbound lazy loading generally follows:

1. Import/config/entity/binding/namespace tables are loaded, with entity slots
   holding lazy section references.
2. A name lookup or entity-table reference calls into lazy loading outside this
   chunk, eventually invoking `read_cluster`.
3. `read_cluster` seeds imports, reconstructs binding/declaration/definition
   records with `trees_in`, merges duplicates by merge key, and defers
   function/codegen and incomplete-array completion work until after the raw
   cluster is read.

## State

Important state read or mutated in this chunk includes:

- `trees_out`/`trees_in` back-reference tables, duplicate maps, post-load decl
  vectors, post-process function/type queues, `unused` use-marking suppression,
  and overrun flags.
- `depset` flags: definition, import, TU-local, exposure, ignored exposure,
  pending, unreached, special, recursive merge-key, entry, hidden binding,
  friend/type specialization flags.
- Global/module tables: `modules`, `modules_hash`, `entity_ary`, `entity_map`,
  `pending_table`, `keyed_table`, `class_members`, `partial_specializations`,
  `static_aggregates`, `tls_aggregates`, `keyed_classes`, and import remaps in
  `slurp`.
- GCC tree state: `DECL_CONTEXT`, `DECL_NAME`, `TREE_TYPE`, `DECL_INITIAL`,
  `TYPE_FIELDS`, `TYPE_BINFO`, `CLASSTYPE_*`, vtables, thunk chains, friend
  lists, template info, constraints, exception specs, constexpr records, and
  coroutine links.
- Location state: global `spans`, `ord_loc_table`, `macro_loc_table`,
  `ord_loc_remap`, `macro_loc_remap`, `ool`, line-map intervals, and module
  ordinary/macro location ranges.
- Diagnostic classification history from `diagnostics::context`.

## Dependencies

This chunk depends heavily on GCC C++ front-end APIs and data structures:

- Tree predicates/builders such as `TREE_CODE`, `DECL_P`, `TYPE_P`, `EXPR_P`,
  `build_*_type`, `cxx_make_type`, `cp_build_*`, `same_type_p`,
  `cp_tree_equal`, `cp_walk_tree_without_duplicates`, and overload iterators.
- Template machinery such as `node_template_info`, `DECL_TEMPLATE_*`,
  specialization tables, `match_mergeable_specialization`,
  `walk_specializations`, constraints APIs, and template argument comparison.
- Class/member machinery such as class bindings, `TYPE_FIELDS`, binfo chains,
  vtable/thunk support, friend lists, implicit special-member lazy flags, and
  `rest_of_type_compilation`.
- Module infrastructure defined elsewhere in `module.cc`: `bytes_in/out`,
  `trees_in/out` base methods, tree tags, merge kinds, depset class internals,
  `module_state` fields, lazy-loading routines, and binding/entity table
  helpers.
- GCC diagnostics, line maps, ELF section writers/readers, mapper client,
  mangling hooks, varpool/cgraph hooks, and builtin metadata.

## Risks And Edge Cases

- The chunk contains many `FIXME` and `TODO` notes around duplicate-decl
  quality, partial specializations, alias templates, enum/type specialization
  tables, merge-key ordering sufficiency, pending-entity efficiency, and
  diagnostics location precision.
- Merge-key correctness is fragile: function keys include return type only in
  selected cases, constraints differ pre/post C++20, coroutine actor/destroy
  functions use a 2-bit discriminator, and keyed/lambda/local-type cases rely
  on auxiliary tables or block ordering.
- ODR duplicate handling is intentionally partial for function and variable
  definitions (`FIXME:QOI Check matching defn`), while enum definitions get
  explicit mismatch diagnostics.
- TU-local exposure classification affects both correctness and diagnostics.
  It intentionally replaces streamed references with placeholders in some
  definition contexts, may report less direct diagnostics for deep type
  references, and treats some GMF references as warnings/extensions.
- Lazy loading can happen while parsing or instantiating; `read_cluster`
  carefully saves/restores `current_function_decl` and `cfun`, but function
  post-processing still has codegen/linkage side effects.
- Location serialization is sensitive to exhausted line-map ranges, partition
  propagation, adhoc ranges, macro expansion recursion, and imported module
  remaps.
- Binding serialization reconstructs using-decls approximately in some cases
  and uses reverse order for overload-chain construction; incorrect flags can
  affect visibility, hidden friends, exportedness, and duplicate lookup.
- Several readers treat malformed data by setting overrun. Many paths assume
  earlier invariants through `gcc_checking_assert`; release builds may proceed
  with less defensive checking.

## Unresolved Cross-Chunk References

- The beginning of `trees_out::tree_value` is before line 9928, including its
  function signature, initial assertions, ADL dependency hook, tag emission,
  and `start/tree_node_bools` setup.
- Core serialization primitives are defined earlier: `start`, `tree_node_bools`,
  `tree_node_vals`, `lang/core_*` bool/value helpers, `ref_node`, `type_node`,
  `decl_node`, `decl_value`, `tpl_parm_value`, fixed-tree handling, backrefs,
  and stream byte methods.
- Types and constants used throughout are defined earlier: `trees_in`,
  `trees_out`, `depset`, `module_state`, `merge_kind`, `merge_key`,
  `tree_tag`, `cluster_tag` consumers, `loc_spans`, `ord_loc_info`,
  `macro_loc_info`, `slurping`, entity/binding slot types, and dump support.
- Lazy-load entry points are referenced but not defined in this chunk, including
  `module_state::lazy_load`, `import_module_binding`, `set_module_binding`, and
  pending-entity consumers.
- The chunk ends in the middle of location-map handling. The rest of
  `module_state::read_ordinary_maps`, plus macro-map readers, config readers,
  top-level import/export orchestration, and final cleanup code are in later
  chunks.
