# Research: sources/gcc/gcc/lto/lto-partition.cc

## Purpose
`lto-partition.cc` implements WPA-side partition construction for GCC LTO. Its job is to turn the merged symbol/call graph into `ltrans` work units, keep required symbol groups together, estimate partition cost/size, and then rewrite static visibility when cross-partition references would otherwise break code generation.

## Important APIs/Data Structures
- `vec<ltrans_partition> ltrans_partitions`: global output container for all planned `ltrans` units.
- `ltrans_partition_def` from `lto-partition.h`: owns the per-partition encoder, display name, instruction estimate, symbol count, and a lazily allocated `initializers_visited` set used while chasing constant initializers.
- `add_symbol_to_partition` / `add_symbol_to_partition_1`: recursive partition membership builders. They pull in inline clones, required aliases, thunks, comdat peers, and duplicate-only references.
- `join_partitions`, `split_partition_into_nodes`, `undo_partition`: utility operations for merging, splitting, and rewinding speculative partition assembly.
- Public mapping entry points:
  - `lto_1_to_1_map`
  - `lto_max_map`
  - `lto_cache_map`
  - `lto_balanced_map`
  - `lto_locality_map`
- Visibility/renaming entry points:
  - `lto_promote_cross_file_statics`
  - `lto_promote_statics_nonwpa`
- Internal partitioning framework:
  - `partition_set`
  - `partitioner_base`
  - `partitioner_default`

## Control Flow
The file has three major phases.

First, it builds raw partitions. `map_1_to_1` groups symbols by original input file when ordering or TU affinity must be preserved. `create_asm_partitions` handles top-level asm and other non-renamable entities first, then tries to join their file-based partitions without introducing name collisions.

Second, it chooses one of several partitioning strategies:
- `lto_1_to_1_map` keeps source-file groupings.
- `lto_max_map` emits one partition per eligible symbol after forced TU groups are handled.
- `lto_cache_map` starts from file groups, then repeatedly splits or combines them through `partitioner_default` to keep cache-friendly, size-bounded outputs.
- `lto_balanced_map` performs the most algorithmic strategy. It orders functions, incrementally fills a partition, tracks estimated boundary cost from callgraph and IPA reference edges, remembers the best cut point, and rewinds with `undo_partition` if a partition grew past the target window.
- `lto_locality_map` consumes an existing plan from the locality cloning pass and only falls back to balanced partitioning when no locality plan exists.

Third, it sanitizes symbol visibility after partitioning. `lto_promote_cross_file_statics` computes each partition boundary encoder, renames conflicting statics inside each unit, and promotes static definitions to hidden globals when a symbol is referenced from another partition but is not present in that partition's local body set. `lto_promote_statics_nonwpa` performs the simpler unit-wide renaming path when WPA partitioning is not used.

## Dependencies
- Symbol and callgraph infrastructure from `cgraph.h` and `ipa-ref` iteration on `symtab_node`.
- LTO streaming boundary logic from `lto-streamer.h`, especially the encoder and `compute_ltrans_boundary`.
- IPA size summaries and locality planning from `ipa-fnsummary.h` and `ipa-locality-cloning.h`.
- Symbol renaming helpers such as `clone_function_name`, `lto_record_renamed_decl`, and assembler-name queries.
- Partition metadata types declared in `lto-partition.h`.

## Integration Points
- `lto.cc` calls the public mapping functions during WPA after IPA analysis and before file streaming.
- The produced `ltrans_partitions` drive `lto_wpa_write_files`, which streams one object file per partition encoder.
- `lto_promote_cross_file_statics` depends on the exact contents of each partition encoder and therefore runs after partition selection but before stream-out.
- Renaming records are pushed back into per-file LTO metadata with `lto_record_renamed_decl`, so later readers can translate old assembler names.

## Risks
- Partition membership is recursive and stateful. Incorrect `aux` bookkeeping or a missed `undo_partition` case can silently duplicate or drop symbols.
- Static promotion and renaming are correctness-critical. The file explicitly handles top-level asm, transparent aliases, comdat groups, and target label restrictions because a missed edge here would create linker-visible name collisions or cross-partition unresolved references.
- The balanced partitioner optimizes with heuristics, not exact graph cuts. Boundary-cost accounting bugs would skew partition quality or stress later `ltrans` memory use.
- Several ownership paths are manual: partitions, encoders, and `initializers_visited` are raw-pointer-managed.

## Test/Build Signals
- Heavy use of `gcc_assert` and `gcc_checking_assert` shows the file is expected to be exercised in checking builds for partition invariants.
- `dump_file` logging is threaded through every major path, which is a strong signal that `-fdump-ipa-*` style diagnostics are part of expected debugging/validation.
- `fatal_error` is not used much here; correctness failures are primarily caught through assertions and downstream stream/write failures.
- Public entry points align with user-visible partition modes (`1to1`, `max`, `balanced`, `cache`, locality-driven), so option-based LTO regression tests are the natural build signal for this file.
