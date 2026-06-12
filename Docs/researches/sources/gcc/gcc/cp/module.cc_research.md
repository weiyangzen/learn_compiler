# Research: sources/gcc/gcc/cp/module.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_9a3b55572d5f_0001: lines 1-9927
- chunk_cbf7ba29263d_0002: lines 9928-19442
- chunk_a9234139cddc_0003: lines 19443-24133

## Synthesized Findings

### chunk_9a3b55572d5f_0001 lines 1-9927

# Chunk Research: chunk_9a3b55572d5f_0001

Source path: `sources/gcc/gcc/cp/module.cc`  
Line range: 1-9927

## Scope And Role

This chunk is the opening 9,927 lines of GCC's C++ modules implementation. It establishes the design context, format constants, host feature switches, core byte/bit serialization primitives, the ELROND CMI container reader/writer, dependency graph data structures, module state declarations, location-streaming scaffolding, dumping support, and the first major body of tree serialization/deserialization logic.

The visible code is foundational rather than a complete module pipeline. It defines many APIs whose bodies appear later in `module.cc`, and it ends mid-function inside `trees_out::tree_value`. The chunk is enough to describe the on-disk CMI section substrate and a large part of tree node/decl/type streaming, but not enough to cover module import/export orchestration, binding tables, macro handling, location map read/write bodies, or full dependency graph construction.

Important visible phases:

- Lines 1-189 document the module system model: module state ordering, imported entity arrays, module-aware namespace bindings, CMI section layout, lazy loading, SCC-based clustering, and the major implementation classes.
- Lines 191-330 define module version handling, include dependencies, mmap/file I/O feature switches, low-level identifier helpers, dump identifiers, and note lists.
- Lines 356-2311 implement reusable byte buffers, scalar/bit streams, CRC handling, and a bespoke ELF-like ELROND reader/writer.
- Lines 2329-2861 define dependency set objects, pending/keyed entity maps, and tree streaming tag/merge classifications.
- Lines 3015-3360 declare and partially implement `trees_in` and `trees_out`, the module tree reader and writer.
- Lines 3381-3598 declare location span/remap data structures.
- Lines 3602-3692 define `slurping`, the per-module loading state object.
- Lines 3702-4239 declare module loadedness/directness, `module_state`, module hash traits, global module state, entity maps, lazy file-descriptor state, and mapper access.
- Lines 4242-5073 add helper functions for clone/template/entity lookup, dumping, definition assertions, CMI path setup, and small lookup helpers.
- Lines 5074-9927 implement serialization instrumentation and most of the visible tree scalar/boolean/value streaming, plus mergeable declaration streaming through `trees_in::decl_value`, `trees_out::decl_node`, and `trees_out::type_node`.

## APIs And Data Declarations

Versioning and host-format APIs:

- `IS_EXPERIMENTAL`, `MODULE_MAJOR`, `MODULE_MINOR`, `EXPERIMENT`, and `MODULE_VERSION` select CMI format version semantics. Experimental builds encode date-like source versions; release builds use GCC major/minor.
- `version2string(unsigned, verstr_t&)` formats the encoded version for diagnostics and dumps.
- `MAPPED_READING` and `MAPPED_WRITING` are compile-time switches selected from mmap/munmap/msync/sysconf availability.
- `O_CLOEXEC` and `O_BINARY` compatibility shims normalize platform file-open flags.

Identifier and helper APIs:

- `cpp_node(tree)` converts a GCC identifier tree to a cpplib hash node.
- `identifier(const cpp_hashnode *)` converts a cpplib node back to a GCC identifier and suppresses a known array-bounds warning around the underlying macro pattern.
- `nodel_ptr_hash<T>` is a pointer hash trait where entries are not deletable.
- `ptr_int_hash_map` maps arbitrary pointers to signed integers and is used for tree back-reference state and string-table identifier offsets.

Byte and bit stream APIs:

- `data` owns a variable-length buffer with `buffer`, `size`, and `pos`; it provides `use`, `unuse`, `calc_crc`, and a nested `allocator`.
- `data::allocator` provides grow/shrink hooks. The default `simple_memory` allocator uses GCC allocation macros.
- `bytes_in` reads serialized sections. It adds sticky `overrun` tracking, `begin`, `end`, `more_p`, `random_access`, `align`, `read`, `check_crc`, `get_crc`, and scalar readers `u32`, `c`, `i`, `u`, `z`, `loc`, `wi`, `wu`, `str`, `buf`, and `cpp_node`.
- `bytes_out` writes serialized sections. It stores an allocator pointer and provides `begin`, `end`, `set_crc`, `align`, `write`, scalar writers `u32`, `c`, `i`, `u`, `z`, `loc`, `wi`, `wu`, `str`, `buf`, `cpp_node`, formatted text helpers, and instrumentation counters.
- `bytes_in::bits_in` and `bytes_out::bits_out` are RAII bit-stream helpers for densely packing booleans into 32-bit chunks. Their destructors flush partially used words.

ELROND CMI container APIs:

- `elf` defines the CMI container constants and on-disk `ident`, `header`, and `section` structures. It stores `hdr`, `sectab`, `strtab`, `fd`, and sticky `err`.
- `elf::get_error`, `set_error`, `begin`, and `end` provide common error and close behavior.
- `elf_in` reads existing CMIs. Visible APIs include `freeze`, `defrost`, `preserve`, `release`, `grow`, `shrink`, `get_section`, `get_section_limit`, `read`, `find`, `begin`, `end`, and `name`.
- `elf_out` writes CMIs and is also a `data::allocator` for streaming buffers. It tracks identifier-to-string-table offsets, file position, and optional mmap window state. Visible APIs include `name`, `qualified_name`, `add`, `begin`, `end`, and mmap-specific `create_mapping`/`remove_mapping`.

Dependency and merge APIs:

- `depset` represents a dependency graph node for a declaration, namespace binding, specialization, partial specialization, using declaration, TU-local entity, or redirect.
- `depset::entity_kind` and private `disc_bits` encode entity kind and flags in `discriminator`.
- `depset` exposes predicates for binding/entity kind, definition availability, pending entities, TU-local status, TU-local references/exposures, imports, hidden bindings, recursion markers, and specialization kinds.
- `depset::traits` makes `depset *` usable in `hash_table` keyed by `{context,name}` or `{entity,null}`.
- `depset::hash` declares dependency table operations: dependency lookup/creation, namespace entity discovery, specialization/class entity discovery, dependent ADL discovery, finalization, SCC connection, and diagnostics for bad TU-local references. Most bodies are outside this chunk.
- `depset::tarjan` declares Tarjan SCC state and `connect`.
- `pending_key` and `default_hash_traits<pending_key>` support `pending_map_t`, keyed by namespace and identifier for not-yet-loaded namespace-scope entities.
- `merge_kind` and `merge_kind_name` enumerate how mergeable entities are identified: unique, named, field, vtable, base, partial, enum, keyed, local type, friend specializations, local friends, and template specialization forms.
- `merge_key` carries detailed merge-key data such as ref-qualifier, coroutine discriminator, implicit/explicit object markers, positional index, return/argument types, and constraints.

Tree streaming APIs:

- `tree_tag` defines the stream tags visible in this chunk: null, TU-local, fixed tree, by-value node, by-value decl, template parm, several identifier forms, typedef/derived/variant types, typeinfo, pointer-to-member type, NTTP objects, parameters, enum/member refs, BINFOs, vtables, thunks, clone refs, entity refs, and implicit template refs.
- `walk_kind` distinguishes no-walk, normal walk, and by-value walk.
- `trees_in` extends `bytes_in` with module state, back references, duplicate tracking, post-processing queues, and a `unused` counter that suppresses interior `TREE_USED` marking. It declares APIs for reading tree nodes, values, decls, types, template parameters, definitions, merge keys, duplicates, ODR handling, and post-processing.
- `trees_out` extends `bytes_out` with module state, a tree-to-tag map, dependency table, back-reference counter, section number, TU-local writing state, bit-field storage state, and checking-only import-state validation. It declares APIs for dependency scanning, key ordering, streaming, by-value marking, references, node values, decl/type/template parameter streaming, merge-key writing, definitions, and instrumentation.

Location and module state APIs:

- `loc_spans` stores non-imported ordinary and macro location spans and exposes initialization, open/close, propagation, exhaustion reporting, and ordinary/macro span lookup. Bodies are later.
- `ord_loc_info`/`ord_loc_traits` and `macro_loc_info`/`macro_loc_traits` define hash-table/sorted-vector entries for location remapping.
- `slurping` stores per-import load state: owner remap table, `elf_in`, header bitmap, macro definition/table bytes, location deltas, current/remaining lazy section counters, and LRU value.
- `module_state` stores all visible state for one module: imports/exports bitmaps, parent/name, slurping pointer, flat name, CMI filename, entity range, source location ranges, module location, CRC, owner/remap/substitution indices, loadedness, module/header/interface/partition flags, directness/export flags, CMI notification/init flags, visit flag, and streamed extension bits. It declares the high-level read/write, import table, partition, config, counts, bindings, namespaces, using directives, clusters, inits, pendings, entities, location maps, diagnostics, macro, mapper, and importability APIs used later in the file.
- `module_state_hash` hashes module states by `{name,parent|partition}` and supports both identifier and string-cst header names.

Global state declared in this chunk:

- `module_dump_id`, `note_includes`, `note_cmis`, `module_mapper_name`, `pending_imports`, `cmi_repo`, `cmi_path`, `available_clusters`, `loaded_clusters`, `module_kind`, `fixed_trees`, `global_crc`, `lazy_lru`, `lazy_open`, `lazy_limit`, `lazy_hard_limit`, `modules`, `modules_hash`, `entity_map`, `entity_ary`, `class_members`, `partial_specializations`, `mapper`, `pending_table`, `post_load_decls`, `keyed_table`, `imported_temploid_friends`, `ord_loc_table`, `ord_loc_remap`, `macro_loc_table`, `macro_loc_remap`, `ool`, and the singleton `spans`.

## Control Flow

The low-level serialization path is layered.

1. A writer calls `bytes_out::begin`, optionally reserving the first four bytes for a CRC.
2. Scalar and tree-specific methods append data to the buffer. Small integers use variable-length encodings; strings use a length followed by an aligned NUL-terminated buffer; booleans are packed by `bits_out`.
3. `bytes_out::end` computes and stores the section CRC when a CRC accumulator is supplied, then asks `elf_out::add` to write the buffer as a `SHT_PROGBITS` section. Without a CRC pointer, the section is treated as a string section.
4. The reader mirrors this: `bytes_in::begin` finds/reads a section, verifies CRC, starts after the CRC word, and later `bytes_in::end` reports unread bytes or overruns as data errors.

The ELROND reader validates a host-specific ELF32-like container:

1. `elf_in::begin` obtains the file size, optionally mmaps the full file, and points `hdr.buffer` at the mapping or reads the header.
2. It verifies ELF magic, class, endian marker, version, type, machine, OS ABI, section header offset, and section entry size.
3. It handles `SHN_XINDEX` escape values for large section/string-table indices.
4. It reads the section table and string table, verifies the string table is NUL-delimited, and records offsets needed for mmap defrosting.
5. Section lookup by name scans the section table backwards.

The ELROND writer builds a new container:

1. `elf_out::begin` initializes string/section tables, emits the empty string and undef section, optionally creates the first write mapping, and reserves a blank header.
2. Data sections are written 16-byte aligned. Mapped writing grows/remaps a moving window; non-mapped writing calls `write(2)` and explicit zero padding.
3. `elf_out::end` writes `.strtab`, encodes escape values in section zero if needed, writes the section table, seeks/remaps to the beginning, fills the final header, rewrites it, truncates mapped files to the final length, frees tables, and closes the fd.

The visible dependency-control shape:

- `depset` records graph edges in `deps`; `cluster` is first an SCC identifier and later an entity number; `section` is the output section and also doubles as Tarjan lowlink during SCC construction.
- `depset::hash` is designed to be used in three `trees_out` walk modes: initial dependency discovery, key-order walking, and actual streaming. The object can be chained to an original table for key ordering.
- TU-local flags distinguish entities that cannot be exposed from ones tolerated under the non-strict migration behavior for global-module-fragment variables/functions.

The tree streaming flow visible in this chunk:

1. `trees_out::begin` marks fixed trees in `tree_map` using positive tags and optionally starts the byte stream. `trees_out::end` unmarks trees and optionally writes the section.
2. `trees_out::ref_node` handles nulls, back references, and fixed-tree references before deciding whether the caller should walk a node by value.
3. `trees_out::start` writes enough allocation metadata for a fresh node: tree code unless already supplied, VL operand length, integer constant width, OMP clause code, string/raw-data payloads, vector constant layout, BINFO base count, or TREE_VEC length. `trees_in::start` mirrors allocation and rejects unsupported or invalid codes.
4. `tree_node_bools` writes packed core flags and optionally C++ `lang_decl`/`lang_type` booleans. The reader allocates raw language-specific storage when the boolean says it is present.
5. `core_vals`, `lang_decl_vals`, `lang_type_vals`, and `tree_node_vals` serialize structural fields. Fields are selected by `CODE_CONTAINS_STRUCT` and then by exact `TREE_CODE`.
6. `tpl_parm_value` handles template parameter groups specially, including template-template parameters, inner result declarations, associated parameter types, placeholder-auto fields, template headers, and canonicalization on read.
7. `decl_value` handles mergeable by-value declarations. It streams merge kind, allocation metadata, booleans, optional template result/type/stub nodes, container and merge key, definitions, specialization info, constraints, entity installation, keyed attached declarations, typedef cloning data, constructor/destructor clone flags, TLS model, and local member/function definitions. The reader mirrors this and either installs a new declaration or deduplicates against an existing one.
8. `decl_node` handles references to declarations without always writing full values: parameters through function context, enum constants through enum/name, data members through class/name or index, vtables by class vtable index, typeinfo by pseudo-typeinfo index, NTTP objects by argument/name, thunks by target and offsets, clones by clone target/name/vindex, implicit templates through the template decl, and normal module entities by import/index.
9. `type_node` handles type references: variants from a root type plus qualifier/exception/ref-qualifier deltas, typedef-like named types through their `TYPE_DECL`, pointer-to-member function types through the underlying function type, and derived types by base type plus code-specific payload.
10. The chunk ends at the start of `trees_out::tree_value`. Visible logic asserts non-type by-value nodes, rejects most ordinary decls by value, and during initial scans adds dependent ADL entities for expressions before writing the `tt_node` tag and node allocation/booleans.

## State

Serialization state:

- `data::buffer/size/pos` form the core cursor state for every stream.
- `bytes_in::overrun` is sticky and causes later `end` calls to mark the source CMI bad.
- `bytes_out::spans` and `lengths` collect write instrumentation for zero/one bit spans, bit-packing bytes, and total byte blocks.
- `trees_out::tree_map` uses `TREE_VISITED` as a temporary mark for fixed trees, back references, and forced by-value nodes. `unmark_trees` must clear every visited tree seen in the map.
- `trees_in::back_refs` stores already-read trees addressed by negative tags. `back_ref` validates both the tag range and the retrieved tree code.
- `trees_in::duplicates` maps existing merged declarations or BINFOs to duplicate nodes plus a low-bit diagnostic marker.
- `trees_in::post_decls` and `post_types` accumulate nodes needing deferred fixups after a read batch.
- `trees_in::unused` suppresses `TREE_USED` marking for contexts such as vtable references in BINFOs.

CMI/container state:

- `elf::err` is sticky: subsequent errors preserve the first failure.
- `elf_in` can be frozen by closing/unmapping an idle CMI and later defrosted by reopening the same file, checking size and inode/device where available, then recreating mapping-relative pointers.
- `elf_out` tracks file position separately from section-table positions and may use an mmap window whose `offset` and `extent` change as section data grows.
- CRCs are stored in the first four bytes of normal data sections and accumulated into a caller-supplied aggregate with `crc32_combine`.

Module state:

- `modules[0]` is always the current TU; imported modules start at index 1.
- `entity_map` maps `DECL_UID` to flattened `entity_ary` indices. While writing, checking builds use negated indices for entities from the current module.
- `entity_ary` slots initially identify sections, then are overwritten with the actual declaration after lazy import.
- `module_state::entity_lwm/entity_num` define each module's slice of `entity_ary`; `import_entity_module` binary-searches imported modules by that range.
- `slurping` owns load-time remapping from CMI-local owner numbers to current owner numbers, lazy-section counters, macro sections, and location deltas.
- Lazy loading has process-wide `lazy_lru`, `lazy_open`, `lazy_limit`, and `lazy_hard_limit` counters. The file-descriptor limiting behavior is declared here but implemented later.

Tree semantic state:

- Some TREE flags are deliberately not serialized because they are TU-local state or should be recomputed by importers: examples include `asm_written`, `TREE_USED`, pending template flags, some initialized/external/interface states, `odr_used`, `not_really_extern`, and function-specific target/optimization nodes.
- `get_importer_interface` adjusts streamed external/interface-related flags for public, vague-linkage, explicit-instantiation, header-unit, and `gnu_inline` cases.
- OpenMP/OpenACC node streaming sets or checks `module_state::extensions` bits (`SE_OPENMP_SIMD`, `SE_OPENMP`, `SE_OPENACC`) to reject unsupported extension nodes when reading.
- Imported temploid friend instantiations are associated with their originating temploid through `imported_temploid_friends`.
- `keyed_table` records ODR-keyed attached entities, such as lambdas keyed to namespace-scope declarations.

## Dependencies

Internal GCC dependencies:

- The file relies heavily on GCC C++ front-end tree layout and macros from `cp-tree.h`, including declaration/module flags, template info, type flags, class layout state, BINFO helpers, overload/operator helpers, constraints, and C++-specific `lang_tree_node` variants.
- It depends on GCC generic tree infrastructure from `coretypes.h`, `tree-iterator.h`, `stor-layout.h`, and global tree arrays (`sizetype_tab`, `integer_types`, `global_trees`, `c_global_trees`, `cp_global_trees`).
- It depends on diagnostics (`tree-diagnostic.h`, `toplev.h`, `intl.h`, `global_dc`) for error, warning, inform, and dump output.
- It depends on bitmap, vec, hash-map, hash-table, GC/GTY, and allocation infrastructure throughout GCC.
- It depends on cpplib for macro and identifier interoperability (`cpp_reader`, `cpp_hashnode`, `cpp_macro`) and on `mkdeps`/`incpath` for mapper/dependency integration declared later.
- It depends on cgraph/varasm and ABI/codegen helpers for linkage, aliases, TLS, builtins, vtables, thunks, constructor/destructor clones, and vague-linkage decisions.

External/system dependencies:

- zlib provides `crc32` and `crc32_combine`.
- POSIX-style file APIs provide `open`, `close`, `fstat`, `lseek`, `read`, `write`, `mkdir`, `ftruncate`, and optional `posix_fallocate`.
- Optional mmap support uses `mmap`, `munmap`, `msync`, `madvise`, `sysconf(_SC_PAGE_SIZE)`, and file-backed mappings.
- Cody mapper support is included through `mapper-client.h`, with networking disabled in this translation unit by `CODY_NETWORKING 0`.

Cross-file/local dependencies not fully visible in this chunk:

- `binding_slot`, namespace binding machinery, module slot constants, and functions such as `add_module_namespace_decl`, `get_originating_module_decl`, `header_module_p`, `retrofit_lang_decl`, and many template/specialization helpers are declared in GCC headers or later source.
- Many `module_state`, `depset::hash`, `loc_spans`, tree definition, macro, and public module API bodies are later in `module.cc`.
- The on-disk format depends on exact host endianness, tree layout, GCC version/module version, and the set/order of fixed trees.

## Risks And Edge Cases

- The CMI format is host- and version-specific. `elf_in::begin` rejects mismatched class/endian/version/container fields, and the design notes explicitly do not promise inter-version compatibility.
- The ELROND implementation uses a 32-bit section/file format. Very large CMIs or too many sections rely on error handling/escape values, and the comments note that full ELF overflow mechanisms are not implemented.
- CRC verification detects corruption for normal data sections, but string sections and the outer ELF-like structure rely on separate structural checks. `bytes_in::begin` treats missing/corrupt sections as `E_BAD_DATA`.
- `bytes_in::str` trusts serialized lengths after checking overrun and requires a trailing NUL. A bad length can trigger overrun and null substitution.
- Bit packing assumes bool streams are not mixed with non-bool scalar streaming until `bflush` has run. The code enforces this by local RAII and explicit flushes before language-specific groups.
- Mapped reading assumes no concurrent writer mutates the CMI. The comment says such a writer is wrong; the code does not defend against active hostile modification beyond structural checks and CRCs.
- `elf_in::defrost` treats size/inode/device mismatch as `EMFILE`, which is an overloaded signal for "not the same frozen file".
- `elf_out::remove_mapping` records errors after `msync`/`munmap`, but at that point the output may already be partially written.
- Tree streaming is tightly coupled to raw GCC tree layouts. Adding, reinterpreting, or moving tree fields requires matching write/read changes and versioning.
- Some flags are intentionally not streamed and must be recomputed. Incorrect recomputation could change ABI, codegen, warning behavior, or module visibility.
- `DECL_INTERFACE_KNOWN`, `DECL_EXTERNAL`, vague linkage, explicit instantiation, `gnu_inline`, header units, vtables, TLS wrappers, and imported template friends all have special cases that can cause subtle cross-TU emission bugs.
- Lazy loading and tree reading can recursively trigger other loads. The design depends on module dependency order and intra-module SCC ordering to avoid bad references.
- Duplicate declaration merging is complex. The reader may discard a freshly read node in favor of an existing one, but still needs to read enough definition/body data for ODR checking without corrupting the existing node.
- TU-local exposure handling has strict and non-strict modes. The non-strict behavior intentionally tolerates some global-module-fragment references for migration, which can hide portability issues.
- Function-specific `target` and `optimize` state is not serialized; the writer warns that these attributes are currently unsupported in modules.
- OpenMP/OpenACC tree nodes are gated by streamed extension bits. A mismatch between written nodes and advertised extensions is treated as bad data.
- The line range ends inside `trees_out::tree_value`, so the visible body is syntactically incomplete and must not be interpreted as the full by-value non-mergeable node algorithm.

## Unresolved Cross-Chunk References

- `trees_out::tree_value` starts at line 9899 and continues past line 9927. The next chunk is needed for the rest of by-value non-mergeable node writing and the corresponding `trees_in::tree_value` behavior.
- `trees_out::tree_node` and `trees_in::tree_node` are declared in this chunk but their main dispatch bodies are outside this line range.
- Most `depset::hash` algorithms are declared but not implemented here, including dependency slot creation, namespace/entity discovery, dependent ADL discovery, finalization, Tarjan SCC connection, and TU-local diagnostics.
- `loc_spans::init`, `open`, `close`, `maybe_propagate`, `ordinary`, and `macro` are declared but not implemented in this chunk.
- Most `module_state` methods are declarations only here: CMI read/write orchestration, imports, partitions, config/count sections, bindings, namespaces, clusters, inits, pendings, entities, location maps, diagnostics, macros, mapper import, and importability checks are later.
- Definition streaming APIs such as `write_definition`, `read_definition`, `mark_function_def`, `write_function_def`, `read_class_def`, and related class/enum/var logic are declared but their bodies are later.
- Merge-key helpers such as `get_merge_kind`, `decl_container`, `key_mergeable`, `binfo_mergeable`, duplicate matching, and ABI tag checks are partly used in this chunk but defined later.
- Public module entry points and global initialization/finalization logic are outside this chunk, so the full lifecycle from command-line module options through mapper communication to CMI emission/import cannot be completed from this report alone.


### chunk_cbf7ba29263d_0002 lines 9928-19442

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


### chunk_a9234139cddc_0003 lines 19443-24133

# Chunk Research: chunk_a9234139cddc_0003

Source path: `sources/gcc/gcc/cp/module.cc`
Line range: 19443-24133

## Overview

This chunk covers the later C++ modules implementation in `module.cc`. It starts inside the tail of `module_state::read_ordinary_maps`, then implements macro map/definition streaming, imported macro resolution, static initializer streaming, CMI count/config serialization, top-level CMI write/read orchestration, lazy module loading, import visibility, module ownership metadata on declarations, header-unit include translation, module initialization/finalization, and module-related option/preprocessor hook setup.

The code is state-heavy and sits at the boundary between GCC C++ front-end trees, libcpp preprocessing, ELF-like CMI storage, Cody module mapper requests, line maps, GC-managed vectors/bitmaps, and diagnostic reporting. Most operations either serialize/deserialize CMI sections or update global module state used by lookup and later semantic checks.

## APIs

- `module_state::read_ordinary_maps()` is already in progress at line 19443. The visible tail reads filename strings and ordinary line-map records, allocates raw line maps, remaps locations into the current `line_table`, updates `ordinary_locs` and `line_table->highest_location`, and closes propagated spans.
- `module_state::read_macro_maps()` reads `.mlm` macro line maps, reserves a descending macro-location range, recreates each `line_map_macro` with `linemap_enter_macro`, and reconstructs compressed token-location runs.
- `module_state::write_define()` and `module_state::read_define()` serialize and deserialize `cpp_macro` definitions, including function-like parameters, token metadata, macro arguments, identifier spellings, and concatenated string/number/comment token bytes.
- `macro_export` stores a local exported macro definition plus an undef location. `macro_import` stores one or more imported/exported macro slots with packed module and defness bits, plus per-slot offsets into `macro_exports` or imported `.def` sections.
- `prepare_macros()`, `write_macros()`, `read_macros()`, `install_macros()`, `import_macros()`, `undef_macro()`, and `deferred_macro()` implement header-unit macro export/import, deferred macro loading, and consistency diagnostics for conflicting visible imported macros.
- `write_inits()`, `read_inits()`, and `post_load_processing()` stream static/TLS initializer declarations for header units and run delayed declaration processing after lazy loads or initializer loads.
- `write_counts()`, `read_counts()`, `write_config()`, `read_config()`, and `note_cmi_name()` serialize/read CMI metadata: version, CRCs, module name, target/host, dialect, extension flags, fixed global tree checksum, partition/interface flags, import/entity counts, location ranges, and active-initializer state.
- `write_begin()` and `write_end()` are the high-level CMI emission phases. `write_begin()` computes remapped imports/partitions, builds dependency sets, writes clusters and side tables, writes line maps/macros/inits/counts, and frees temporary remap vectors. `write_end()` writes config and README sections after dynamic initializer knowledge is available.
- `read_initial()`, `read_preprocessor()`, and `read_language()` load a CMI in phases: config/imports/locations, preprocessor macro state, then language entities, namespaces, bindings, pendings, clusters, and initializer declarations.
- Lazy loading APIs include `maybe_defrost()`, `load_section()`, `maybe_completed_reading()`, `check_read()`, `open_slurp()`, `do_import()`, `freeze_an_elf()`, `lazy_load()`, `lazy_load_binding()`, and `lazy_load_pendings()` overloads.
- Visibility and ownership helpers include `module_name()`, `get_import_bitmap()`, `visible_instantiation_path()`, `visible_from_instantiation_origination()`, `module_state::set_import()`, `get_originating_module_decl()`, `get_originating_module()`, `get_importing_module()`, `module_may_redeclare()`, `set_instantiating_module()`, `set_defining_module()`, `set_defining_module_for_partial_spec()`, `set_originating_module()`, `check_module_decl_linkage()`, `maybe_key_decl()`, `propagate_defining_module()`, `transfer_defining_module()`, and `remove_defining_module()`.
- Module naming/import preprocessing APIs include `set_flatname()`, `check_importable()`, `direct_import()`, `import_module()`, `declare_module()`, `module_global_init_needed()`, `module_determine_import_inits()`, `module_add_import_initializers()`, `canonicalize_header_name()`, `module_state::set_filename()`, `maybe_translate_include()`, `begin_header_unit()`, `module_begin_main_file()`, `preprocess_module()`, and `preprocessed_module()`.
- Initialization/finalization APIs include `init_modules()`, `maybe_check_all_macros()`, `finish_module_processing()`, `late_finish_module()`, `fini_modules()`, `handle_module_option()`, and `module_preprocess_options()`.

## Control Flow

CMI writing starts in `finish_module_processing()`. If the current TU is a module interface or header unit and syntax-only/error/template-error gates allow output, it opens a temporary CMI path, constructs a `module_processing_cookie`, and calls `module_state::write_begin()`. The delayed `late_finish_module()` receives whether the module initializer is non-empty, records that in `config.active_init`, calls `write_end()`, finishes the ELF writer, renames the temporary file over the final CMI, notifies the mapper with `ModuleCompiled`, or removes failed output.

`write_begin()` first computes import remapping and partition elision, promoting direct imports from partitions where needed and rejecting unexported interface partitions. It builds a `depset::hash`, adds specializations and namespace/class entities, resolves dependencies, computes SCCs, sorts ordinary location imports, and writes diagnostic classification. It then assigns cluster sections, writes entity clusters, entity tables, namespace tables, using-directives, bindings, pending unnamed entities, import/partition tables, ordinary and macro line maps, header-unit macros and initializers, counts, and finally frees remapping state.

CMI reading is staged. `do_import()` opens the CMI, changes the import location into a module line-map location, marks the module as config-loaded, and calls `read_initial()`. `read_initial()` validates config, prepares and reads line maps, allocates import remap and entity slots, reads import/partition tables, assigns this module's global module number, reads macro maps, and reads diagnostic classifications. `read_preprocessor()` recursively loads direct header imports, marks the current header visible, slurps macro definition/table sections, and may release string-table data for preprocessing-only mode. `read_language()` recursively loads language state for direct imports, reads counts/entities/namespaces/using-directives/bindings/pendings, optionally eagerly loads all clusters, reads header-unit initializer declarations, and releases CMI string tables.

Lazy loading routes through `lazy_load_binding()` or `lazy_load_pendings()`. They suppress template-context effects, prevent GC with `function_depth`, guard against recursive lazy loads, call `module_state::load_section()`, run `post_load_processing()`, and turn failures into fatal diagnostics with context. `load_section()` defrosts the underlying ELF reader if needed, temporarily sets `slurp->current` to the requested section, reads the cluster, verifies the requested lazy slot was filled, reports CMI cluster errors, and calls `maybe_completed_reading()` to close slurp state once all clusters are consumed.

Macro import resolution is deferred. `install_macros()` reads the imported macro name table and appends per-module slots to each `cpp_hashnode`'s `deferred` import list. Actual macro definitions are read by `deferred_macro()` only when libcpp requests a deferred macro. It computes visible headers, removes shadowed imports after visible `#undef`s, reads `.def` payloads at recorded offsets, compares visible definitions with `cpp_compare_macros()`, and emits an error or end-of-file warning for inconsistent imported macros.

`preprocess_module()` is the front-end hook for module control lines. It records module declarations, marks direct imports and locations, queues imports needing mapper filenames, and for header imports needing macro state performs a pending-import wave: resolve mapper names, preserve/restore line maps, import pending configs in monotonic module-number order, read the selected header's preprocessor state, and import its transitive macros. `preprocessed_module()` runs at the end of tokenization to resolve any remaining pending import names, close spans, emit dependency metadata, and declare a preprocessed header unit if necessary.

Include translation flows through `maybe_translate_include()`, installed as libcpp's `translate_include` callback. It canonicalizes the header path, asks the Cody mapper whether to keep text, import, or report an error, validates importability by opening/checking the CMI config, optionally redirects standard importable headers to `bits/stdc++.h`, emits requested notes, and if translating returns synthetic `__import "path" [[__translated]];` source text aligned to the original include column.

Declaration ownership helpers are called from semantic code outside this chunk. They normalize a declaration to the owning namespace-scope entity, attach module purview/export/import flags, enforce redeclaration compatibility between global-module and named-module ownership, propagate imported temploid friend ownership, remember class members and partial specializations that must be emitted, and key local/lambda types to stable namespace-scope contexts for ODR merging.

## State

- Location state includes `ordinary_locs`, `macro_locs`, `line_table->highest_location`, `spans`, `macro_loc_remap`, `ord_loc_remap`, and the ordered ordinary-location vector `ool`.
- Macro state uses global `macro_imports`, GC vector `macro_exports`, `headers`, each `cpp_hashnode::deferred`, `macro_import::slot::bits`, `slot.offset`, and `.def`/`.mac` sections stored in `slurp->macro_defs` and `slurp->macro_tbl`.
- CMI load state lives in `module_state::slurp`, `slurp->remap`, `slurp->headers`, `slurp->current`, `slurp->remaining`, `slurp->lru`, `loadedness`, `lazy_open`, `lazy_limit`, `lazy_hard_limit`, `lazy_lru`, `available_clusters`, and `loaded_clusters`.
- Module graph state includes global `modules`, `modules_hash`, per-module `mod`, `parent`, `name`, `flatname`, `filename`, `directness`, `module_p`, `interface_p`, `exported_p`, `imports`, `exports`, `entity_lwm`, `entity_num`, and `active_init_p`.
- Entity/language state includes `entity_ary`, `entity_map`, `pending_table`, `keyed_table`, `imported_temploid_friends`, `class_members`, `partial_specializations`, `post_load_decls`, `static_aggregates`, `tls_aggregates`, and `lazy_snum`.
- Config/checksum state includes `module_state_config`, `crc`, `global_crc`, `fixed_trees`, `extensions`, `MODULE_VERSION`, target/host strings, dialect string, import/partition/entity counts, location range bits, and active initializer flags.
- Mapper/preprocessor state includes `mapper`, `module_mapper_name`, `pending_imports`, `note_includes`, `note_cmis`, `flag_header_unit`, `flag_modules`, libcpp callbacks, dependency output, and Cody packet responses.
- Write-finalization state is carried by `module_processing_cookie`, which owns the `elf_out`, final CMI path, temporary path, active config, CRC, and whether `write_begin()` successfully started.

## Dependencies

- Serialization depends on `bytes_in`, `bytes_out`, `trees_in`, `trees_out`, `elf_in`, `elf_out`, section names derived from `MOD_SNAME_PFX`, and helper methods defined earlier/later in `module.cc` such as `write_prepare_maps`, `read_prepare_maps`, `write_cluster`, `read_cluster`, `write_entities`, `read_entities`, `write_imports`, and `read_imports`.
- Line-map handling depends on libcpp line-map APIs including `line_map_new_raw`, `linemap_enter_macro`, `linemap_module_loc`, `linemap_module_reparent`, `linemap_module_restore`, `linemap_lookup`, `ordinary_loc_of`, `MAP_START_LOCATION`, and `LINEMAPS_*` macros.
- Macro handling depends on libcpp structures and APIs: `cpp_reader`, `cpp_hashnode`, `cpp_macro`, `cpp_token`, `cpp_forall_identifiers`, `cpp_user_macro_p`, `cpp_set_deferred_macro`, `cpp_get_deferred_macro`, `cpp_compare_macros`, `cpp_macro_definition`, `cpp_alloc_token_string`, and token field classification via `cpp_token_val_index`.
- Tree and semantic ownership depends on GCC C++ front-end tree APIs/macros such as `tree`, `DECL_*`, `TREE_CODE`, `STRIP_TEMPLATE`, `node_template_info`, `TYPE_NAME`, `CP_DECL_CONTEXT`, `module_attach_p`, `module_exporting_p`, `retrofit_lang_decl`, `decl_linkage`, `determine_visibility`, and initializer/codegen helpers such as `cp_finish_decl`, `expand_or_defer_fn`, `build_lang_decl`, and `finish_expr_stmt`.
- Dependency clustering depends on `depset::hash`, `depset`, Tarjan SCC ordering, `sort_cluster`, namespace binding tables, specialization tables, and entity/pending maps populated elsewhere.
- Mapper and dependency interactions depend on Cody client packets and flags (`ModuleImport`, `ModuleExport`, `IncludeTranslate`, `ModuleCompiled`, `Cork`, `Uncork`) plus libcpp dependency APIs such as `cpp_get_deps`, `deps_add_dep`, `deps_add_module_target`, and `deps_add_module_dep`.
- Resource and filesystem behavior depends on host APIs and macros: `open`, `rename`, `unlink`, `errno`, `setrlimit`, `getrlimit`, `RLIMIT_NOFILE`, `O_CLOEXEC`, `O_BINARY`, `create_dirs`, and platform-dependent mapped reading/writing modes.
- GC and allocation depend on GCC's `ggc_alloc`, `ggc_alloc_atomic`, GC vectors/bitmaps, `vec_safe_*`, `BITMAP_GGC_ALLOC`, `ggc_collect`, and GTY roots, ending with `#include "gt-cp-module.h"`.

## Risks

- The chunk begins mid-function, so the opening conditions and local variables for `read_ordinary_maps()` are not visible here. The visible logic assumes earlier validation of location counts and range bits.
- Line-map reconstruction and lazy span propagation depend on precise location arithmetic. Off-by-one errors around `ordinary_locs.first`, `ordinary_locs.second`, macro low-water marks, or `highest_location` can corrupt diagnostics and imported source locations globally.
- `read_define()` allocates macro and token storage with exact size formulas and then fills token union arms based on streamed token types. Malformed streams are mostly guarded by `sec.set_overrun()`, but future token layout changes must keep serialization and deserialization in lockstep.
- Imported macro resolution intentionally leaks some token string data when a deferred imported macro was resolved before a later import. The comment treats this as uncommon, but macro-heavy header units can amplify unreclaimable cpp objstack use.
- `macro_import` packs a single slot into a union distinguished by low bits in `slot::bits`; this relies on bit layout, endian-specific field order, and nonzero defness. Incorrect initialization or layout changes could reinterpret a pointer as a slot.
- CMI config validation has many early `goto done` exits after marking overrun. A missed check can allow mismatched compiler version, target, dialect, extension set, global tree checksum, module name, or CRC to proceed into later deserialization.
- Lazy loading suppresses GC using `function_depth` and relies on `post_load_processing()` not causing GC. Violating this invariant while `trees_in` data or partially loaded clusters are live can create hard-to-debug memory issues.
- File descriptor pressure is handled by freezing/defrosting ELF readers and optionally raising `RLIMIT_NOFILE`. Bugs in LRU accounting (`lazy_open`, `slurp->lru`) can leave too many CMIs open or close one whose macro sections still need preservation.
- `late_finish_module()` unlinks the destination before `rename()`, and the comment notes a race in erroneous concurrent builds. Parallel writers of the same CMI path can remove or replace one another's output.
- Include translation synthesizes source text and can redirect standard headers to `bits/stdc++.h` under specific heuristics. Incorrect canonicalization, mapper answers, or redirect filtering can change whether a header is compiled textually or as an import.
- `module_may_redeclare()` and ownership propagation encode subtle C++ module rules. Misidentifying the originating declaration for fields, enum constants, friend templates, or specializations can produce wrong acceptance/rejection of redeclarations.
- Cleanup in `fini_modules()` frees many global structures while preserving only module-name lookup needs. Later code must not assume `entity_ary`, pending/keyed maps, macro vectors, or mapper state remain valid after finalization.

## Unresolved Cross-Chunk References

- Lines before 19443 contain the beginning of `read_ordinary_maps()`, including its signature, local setup, validation of `num_ord_locs`, and earlier line-map serialization counterpart details.
- Earlier chunks define many core types and globals used here: `module_state`, `slurping`, `module_state_config`, `binding_slot`, `depset`, `pending_key`, `macro_loc_remap`, `ord_loc_remap`, `spans`, `lazy_snum`, and section-count enum values such as `MSC_HWM`.
- The write/read helpers invoked by `write_begin()` and `read_language()` are mostly outside this chunk, including cluster streaming, entity streaming, namespace and binding streaming, pending entity streaming, imports/partitions tables, diagnostic classification, and map preparation.
- `recursive_lazy()`, `find_pending_key()`, `import_entity_index()`, `import_entity_module()`, `get_primary()`, `get_module()`, `get_mapper()`, `maybe_add_cmi_prefix()`, and many module-kind predicates are referenced but not defined in this line range.
- The semantic call sites for `set_originating_module()`, `check_module_decl_linkage()`, `maybe_key_decl()`, `transfer_defining_module()`, and lazy binding hooks are outside this chunk, so this report cannot fully determine all ordering constraints.
- The file ends at this chunk's line range with `#include "gt-cp-module.h"`, whose generated GTY marking code is not visible but is required for the GC-managed state declared throughout `module.cc`.

