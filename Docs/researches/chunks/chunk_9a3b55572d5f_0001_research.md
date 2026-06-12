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
