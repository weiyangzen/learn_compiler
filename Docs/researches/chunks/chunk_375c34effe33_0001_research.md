# Chunk Research: chunk_375c34effe33_0001

Source: `sources/valgrind/memcheck/mc_main.c`  
Line range: 1-6944

## Scope And Purpose

This chunk contains most of Memcheck's main runtime implementation: shadow memory for addressability and definedness, partial-byte V-bit storage, ignored address ranges, slow and fast helper paths for instrumented loads/stores, origin tracking cache infrastructure, stack/redzone helpers, memory/register event callbacks, command-line option parsing, client block management, and the first part of gdb monitor command handling.

The chunk does not contain the final part of `handle_gdb_monitor_command`, client request dispatch, profiling finalization, origin load/store helper tail, or tool setup/fini registration. Those are cross-chunk dependencies.

## APIs And Entry Points

- Shadow memory mutation/read APIs exported with `MC_`: `MC_(make_mem_noaccess)`, `MC_(make_mem_undefined_w_otag)`, `MC_(make_mem_defined)`, `MC_(copy_address_range_state)`, `MC_(check_mem_is_noaccess)`, `MC_(is_within_valid_secondary)`, `MC_(is_valid_aligned_word)`, and ignored-range queries.
- Generated-code helper APIs: `MC_(helperc_LOADV{8,16,32,64,128,256}{be,le})`, `MC_(helperc_STOREV{8,16,32,64}{be,le})`, stack redzone helpers `MC_(helperc_MAKE_STACK_UNINIT_w_o)`, `MC_(helperc_MAKE_STACK_UNINIT_no_o)`, `MC_(helperc_MAKE_STACK_UNINIT_128_no_o)`, and value-check failure helpers with or without origin tags.
- Core event callbacks in this chunk include memory checks, mmap/mprotect/startup memory creation, post-write definedness marking, register read/write tracking, and register/memory copy hooks.
- User-facing configuration is parsed by `mc_process_cmd_line_options`, with defaults for leak checking, origins, partial loads, fill bytes, ignored ranges, stacktrace retention, expensive definedness checks, and xtree leak output.
- Debugger/monitor-facing APIs begin with `handle_gdb_monitor_command`, including help, V-bit inspection, leak checking, memory painting/checking, block listing, `who_points_at`, and the start of `xb`.

## Control Flow

- Initialization flow in this chunk centers on `init_shadow_memory`: build three distinguished secondary maps, point every primary entry at noaccess, initialize auxiliary maps, and create the secondary V-bit table. Origin-cache and NIA cache initialization are defined here but invoked later outside this chunk.
- Normal instrumented memory access uses fast helpers first. The fast path checks alignment and whether the address is in the primary map via `UNALIGNED_OR_HIGH`; all-defined/all-undefined compact states return immediately. Mixed, high-address, unaligned, noaccess, or partially-defined cases fall back to `mc_LOADVn_slow`, `mc_LOADV_128_or_256_slow`, or `mc_STOREVn_slow`.
- Slow loads walk byte-by-byte, converting compact memory V+A states to expanded register V bits. If any byte is unaddressable, they optionally apply the `--partial-loads-ok` exemption for aligned partial word/vector loads, otherwise recording address errors.
- Slow stores walk byte-by-byte, convert expanded V bits back to compact V+A state, maintain secondary V-bit entries for partially-defined bytes, and record a store address error if any target byte is unaddressable.
- Range permission changes use `set_address_range_perms`, split into first partial secondary map, full secondary maps, and final partial secondary map. Full 64 KiB ranges can be represented by a distinguished map and release old concrete maps.
- Stack-pointer adjustment helpers specialize common small allocation/deallocation sizes, using direct aligned 32/64-bit secondary-map updates when possible and falling back to generic range painting otherwise. Redzone uninitialization has optimized 128-byte and 288-byte cases.
- Core memory/register callbacks call the low-level checks and translate failures into Memcheck error records through `MC_(record_*)` functions.
- Monitor commands are parsed through keyword dispatch. The chunk ends while processing `xb`, so that case's full control flow continues in the next chunk.

## State And Data Structures

- Primary shadow map: `primary_map[N_PRIMARY_MAP]` maps 64 KiB address regions to `SecMap` instances. On 32-bit it covers the full address space; on 64-bit it covers the low primary range and high addresses go through auxiliary maps.
- Secondary maps: `SecMap` stores compact two-bit V+A state as `vabits8`/`vabits16`. The distinguished maps represent all-noaccess, all-undefined, or all-defined regions and are copy-on-write.
- Auxiliary high-address map: `auxmap_L1` is a 24-entry self-organizing front cache over `auxmap_L2`, an `OSet` keyed by 64 KiB-aligned base address.
- Secondary V-bit table: `secVBitTable` stores full byte V bits for `VA_BITS2_PARTDEFINED` bytes in `SecVBitNode` groups of 16 bytes, with GC and adaptive growth via `secVBitLimit`.
- Ignored ranges: `gIgnoredAddressRanges` is a `RangeMap` storing `IARKind` values from command line or client requests.
- Origin tracking cache: `ocacheL1` is a two-way set-associative cache of 32-byte lines, backed by 4096 hashed `OSet` trees in `ocachesL2`. Lines store one origin tag per four bytes plus a descriptor mask.
- Stack origin support: `nia_to_ecu_cache` maps next-instruction addresses to depth-one ECUs for redzone origin tagging.
- Client blocks: `cgbs` is a growable array of `CGenBlock` descriptors; live handles are stable indexes, so freed slots are reused rather than compacted.
- Command-line globals under `MC_(clo_*)` define runtime behavior and are consumed by fast paths, error reporting, leak detection, and later setup/fini code.

## Dependencies

- Valgrind public tool APIs provide allocation, address-space management, OSet, RangeMap, option parsing, shadow-register access, gdbserver output, xtree support, and assertions.
- `mc_include.h` supplies Memcheck types, constants, leak enums, origin-kind constants, helper declarations, error-recording APIs, leak detector APIs, and architecture-specific origin shadow mapping declarations.
- `memcheck.h` supplies user request constants used after this chunk and client-facing ABI definitions.
- Optional hand-written assembly helpers in `mc_main_asm.c` depend on exact constants asserted in this chunk and on `primary_map` visibility through `MC_MAIN_STATIC`.
- Architecture macros (`VG_WORDSIZE`, `VGP_*`, `VGA_*`, `VGABI_N32`, Darwin version macros) change primary-map sizing, assembly helper selection, partial-load rules, and large-range warning thresholds.

## Risks And Invariants

- Compact V+A encoding is correctness-critical: code paths that write `VA_BITS2_PARTDEFINED` must also create secondary V-bit entries, while range painters must never write partial states.
- Distinguished secondary maps must never be modified in place. Fast direct stores check `!is_distinguished_sm(sm)` before writing compact state.
- High-address auxiliary map lookup can allocate on reads through `get_secmap_for_reading_high`; `maybe_get_secmap_for` exists for leak checking when allocation must be avoided.
- `UNALIGNED_OR_HIGH` encodes alignment and primary-map coverage assumptions in bit masks; comments and static assertions show this is tied to `N_PRIMARY_BITS` and assembly helpers.
- Origin cache precision is intentionally lossy: it stores at most one origin per four bytes, and comments describe known imprecision for same-word origins and some byte-register cases.
- `set_address_range_perms` frees replaced non-distinguished secondary maps and updates accounting; missed accounting or freeing distinguished maps would corrupt sanity checks.
- Partial-load suppression can hide address errors by design, but pessimizes invalid bytes to undefined to reduce false negatives.
- Monitor and command-line parsers accept user input; range-size and offset sanity limits reduce accidental huge ignored ranges but are policy heuristics rather than proof.

## Unresolved Cross-Chunk References

- `handle_gdb_monitor_command` is incomplete at line 6944; the rest of `xb`, `xtmemory`, and the function close are in the next chunk.
- Client request dispatch beginning after this chunk consumes `mc_get_or_set_vbits_for_client`, client block allocation, ignored-range mutation, mempool/leak APIs, and monitor command handling.
- Tool lifecycle registration (`mc_post_clo_init`, `mc_fini`, `mc_pre_clo_init`) is outside this chunk and determines when initialization, callbacks, and helper tables are wired into Valgrind.
- Origin load/store helpers for `MC_(helperc_b_load*)`, `MC_(helperc_b_store*)`, and SARP origin painting are partly forward-declared or referenced here but implemented later.
- Leak detector functions such as `MC_(detect_memory_leaks)`, `MC_(print_block_list)`, `MC_(who_points_at)`, and address pretty-printers are external to this chunk.
