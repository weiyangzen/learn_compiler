# Research: sources/gcc/gcc/lto-cgraph.cc

## Purpose
`lto-cgraph.cc` serializes and deserializes GCC's symbol table, call graph, variable pool, IPA references, offload symbol tables, and selected optimization summaries for Link Time Optimization. It is the main bridge between in-memory IPA state and the LTO object-file sections that WPA and LTRANS consume.

## Important APIs/Data Structures
- `lto_symtab_encoder_t` management: `lto_symtab_encoder_new`, `lto_symtab_encoder_delete`, `lto_symtab_encoder_encode`, `lto_symtab_encoder_delete_node`, plus predicates for body/initializer/partition flags. This encoder maps `toplevel_node *` instances to dense streamed references and tracks per-node streaming properties.
- `enum LTO_symtab_tags`: on-disk record tags for functions, variables, direct edges, indirect edges, and indirect functions.
- Output path: `output_symtab`, `lto_output_node`, `lto_output_varpool_node`, `lto_output_edge`, `lto_output_ref`, `output_refs`, `output_profile_summary`, `output_cgraph_opt_summary`.
- Input path: `input_symtab`, `input_cgraph_1`, `input_node`, `input_varpool_node`, `input_edge`, `input_ref`, `input_refs`, `merge_profile_summaries`, `input_cgraph_opt_summary`, `input_offload_tables`.
- Partitioning helpers: `select_what_to_stream`, `compute_ltrans_boundary`, `create_references`, `referenced_from_other_partition_p`, `reachable_from_other_partition_p`, and the corresponding "this partition" queries.
- Optimization-summary helpers: `output_node_opt_summary`, `input_node_opt_summary` stream clone info, parameter adjustments, and tree replacement maps.

## Control Flow
On the write side, the file first builds a symbol encoder that assigns deterministic stream references to functions, variables, and asm nodes. `select_what_to_stream` filters symbols for regular LTO versus offload LTO, and `compute_ltrans_boundary` constructs the exact LTRANS partition closure: it preserves clone ancestry order, adds referenced vars/functions, pulls in readonly initializers useful for folding, includes late devirtualization targets, and retains alias/thunk dependencies that local calling conventions still need.

`output_symtab` then writes a `LTO_section_symtab_nodes` block. It emits profile summary data, streams every encoded function/variable node with packed flags and cross-references, writes outgoing call edges in reverse order so call-site association survives reconstruction, terminates the stream with a zero tag, emits top-level asms when applicable, and finally writes a separate refs section. In WPA mode it also writes a cgraph optimization-summary section containing clone/parameter-adjustment metadata needed by later stages.

On the read side, `input_symtab` iterates over all input object files. For each one it reads the symtab section into an `lto_input_block`, reconstructs nodes and edges via `input_cgraph_1`, then reads the refs section, optionally reads optimization summaries in LTRANS mode, and releases the section buffers. After all files are loaded, `merge_profile_summaries` rescales profile counts to a common run count for whole-unit reasoning. Separate entry points load top-level asms and offload tables; the offload reader also diagnoses inconsistent OpenMP `requires` directives across compilation units.

## Dependencies
- Core IPA and symtab layers: `cgraph.h`, `symbol-summary.h`, `symtab-thunks.h`, `symtab-clones.h`, `ipa-utils.h`.
- Tree and streamer support: `tree.h`, `gimple.h`, `tree-streamer.h`, string pool helpers, bitpack/streamer APIs, and LTO section helpers from the wider LTO subsystem.
- Profile and pass metadata: `profile.h`, `tree-pass.h`, `pass_manager.h`.
- OpenMP/offload support: `omp-offload.h`, `omp-general.h`.
- Heavily depends on many global flags such as `flag_wpa`, `flag_ltrans`, `flag_ltrans_devirtualize`, `flag_incremental_link`, and `lto_stream_offload_p`.

## Integration Points
- Producer side: IPA passes populate cgraph, varpool, refs, clone info, and profile data; this file turns that state into section streams used by the object writer.
- Consumer side: LTO front ends use `input_symtab`, `input_toplevel_asms`, and `input_offload_tables` to reconstruct whole-program analysis state before further IPA or code generation.
- Section-level integration is through `lto-section-in/out` helpers and declaration-streaming helpers such as `lto_output_fn_decl_ref`, `lto_input_fn_decl_ref`, and tree stream readers/writers.
- Partition encoders are shared with WPA/LTRANS orchestration: the file both consumes encoder state created earlier and mutates it to reflect the true streaming boundary.

## Risks
- Ordering is critical. Clone origins must appear before clones, edge order must remain reconstructible, and same-comdat/inlined-to references are temporarily serialized as integers and fixed up later.
- Boundary handling is subtle: LTRANS partitions need enough external context to optimize locally without accidentally materializing full bodies or dropping alias/thunk semantics.
- The file packs a large amount of semantic state into bitstreams. Any mismatch between writer and reader layouts is a silent corruption risk that usually surfaces much later as malformed IPA state.
- Profile merging and offload-table consistency checks are correctness-sensitive cross-file operations; mistakes here can skew optimization decisions or miscompile device code.

## Test/Build Signals
- Explicit fatal paths exist for missing required sections (`cannot find LTO cgraph`, `cannot find LTO section refs`) and invalid streams (`bytecode stream: found empty cgraph node`, invalid offload tables).
- `flag_checking` assertions validate encoder invariants and fixup assumptions, especially around node `aux` state and cross-reference presence.
- Functional validation is primarily end-to-end: successful WPA/LTRANS partitioning, correct devirtualization/offload behavior, and stable profile-guided optimization results all depend on this file.
- Dump output from surrounding LTO/IPA passes is useful because the file itself logs encoder partition membership when `dump_file` is enabled.
