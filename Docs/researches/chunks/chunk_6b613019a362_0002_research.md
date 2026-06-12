# Chunk Research: chunk_6b613019a362_0002

Source path: `sources/valgrind/memcheck/mc_main.c`
Line range: 6945-8731

## Scope

This chunk is the closing portion of Memcheck's main implementation file. It starts inside the `vbits` gdb monitor command output path, completes monitor command dispatch with `xtmemory`, then defines the complete `mc_handle_client_request` dispatcher. The second half covers optional memory profiling counters, origin-cache load/store helpers, bulk origin set/clear routines, post-command-line initialization, stats/finalization, watchpoint shadow handling, and the `mc_pre_clo_init` registration entry point that wires Memcheck into Valgrind core.

## APIs And Entry Points

- `mc_handle_client_request(ThreadId tid, UWord* arg, UWord* ret)` is the client-request callback registered later with `VG_(needs_client_requests)`. It accepts Memcheck tool requests, allocator-like block requests, mempool requests, gdb monitor commands, and address-error ignore range requests.
- Monitor command tail:
  - The visible `vbits` case prints address bytes through `gdb_xb`, reads validity bits with `mc_get_or_set_vbits_for_client`, prints `__` for unaddressable bytes, and reports an unaddressable count.
  - The `xtmemory` case parses an optional filename with `VG_(strtok_r)` and calls `MC_(xtmemory_report)(filename, False)`.
- Client request cases include memory checks, memory-state mutation, client block creation/discard, vbit get/set, leak checking and leak counters, malloc-like/custom block lifecycle, overlap-error recording, allocation alignment/size validation, mempool operations, gdb monitor command dispatch, and range-based address-error reporting enable/disable.
- Profiling API under `MC_PROFILE_MEMORY` provides `MC_(event_ctr)[MCPE_LAST]`, a local `MC_(event_ctr_name)` table, `init_prof_mem()`, and `done_prof_mem()`. Without the macro, both functions compile to no-ops.
- Origin helper API visible in this chunk:
  - `merge_origins(UInt or1, UInt or2)`.
  - `MC_(helperc_b_load1/2/4/8/16/32)(Addr a)`.
  - `MC_(helperc_b_store1/2/4/8/16/32)(Addr a, UWord d32)`.
  - `ocache_sarp_Set_Origins(Addr a, UWord len, UInt otag)` and `ocache_sarp_Clear_Origins(Addr a, UWord len)`.
- Setup/finalization API:
  - `mc_post_clo_init()` finalizes behavior after command-line parsing.
  - `print_SM_info()` and `mc_print_stats()` emit debug statistics.
  - `mc_fini(Int exitcode)` emits xtree/malloc/leak reports, warnings, profiling, and stats.
  - `mc_mark_unaddressable_for_watchpoint(PointKind kind, Bool insert, Addr addr, SizeT len)` supports core watchpoints.
  - `mc_pre_clo_init()` is the exported initialization root through `VG_DETERMINE_INTERFACE_VERSION(mc_pre_clo_init)`.

## Control Flow

`mc_handle_client_request` first rejects requests that are neither Memcheck tool requests nor the extra core-defined request IDs it explicitly supports. It then switches on `arg[0]`. Some cases set `*ret` and `break`, flowing to the final `return True`; other cases return immediately after completing side effects. Unknown accepted-looking request codes emit a user warning and return `False`.

Memory-check requests split addressability from definedness. `VG_USERREQ__CHECK_MEM_IS_ADDRESSABLE` calls `is_mem_addressable` and records an address error if needed. `VG_USERREQ__CHECK_MEM_IS_DEFINED` calls `is_mem_defined_comprehensive`, can record both value and address errors, and returns the lower failing address when both classes fail.

Leak requests build a stack-local `LeakCheckParams`. `VG_USERREQ__DO_LEAK_CHECK` maps small integer arguments to `LeakCheckMode` and `LeakCheckDeltaMode`, falling back with warnings for unknown values. The finalizer builds a similar `LeakCheckParams`, optionally expands `--xtree-leak-file`, forces full leak checking and all reachedness categories for xtree leak output, runs detection with a bogus thread id, and frees the expanded filename.

Allocation validation uses a nested switch on `struct AlignedAllocInfo::alloc_kind`. Allocation requests check power-of-two and zero-size rules. Sized delete/free variants look up the allocation in `MC_(malloc_list)` and compare `mc->szB`; aligned delete/free variants compare `orig_alignment` with `mc->alignB`. The default arm asserts false.

Origin loads are hierarchical. Aligned small loads consult a single origin-cache line descriptor; misaligned larger loads split into smaller loads and merge their origins. Larger loads (`16`, `32`) combine `8`-byte chunks. Origin stores mirror this hierarchy: aligned stores directly update descriptor nibbles and origin words; misaligned stores split recursively into smaller stores. Bulk set/clear routines first advance to 32-byte alignment with 1/2/4/8/16-byte stores, process a fast 32-byte loop, then handle the tail.

Initialization is two-phase. `mc_pre_clo_init` registers Memcheck metadata, callbacks, memory trackers, malloc replacements, shadow-memory structures, hash tables, and startup checks before command-line options are known. `mc_post_clo_init` then chooses origin-aware or non-origin stack/brk trackers based on `MC_(clo_mc_level)`, initializes the large origin cache only for level 3, allocates the `MC_Chunk` pool allocator, and enables full xtree memory profiling if requested.

## State And Data Effects

- Shadow memory state is modified through earlier helpers called here: `MC_(make_mem_noaccess)`, `make_mem_undefined_w_tid_and_okind`, `MC_(make_mem_defined)`, `make_mem_defined_if_addressable`, `MC_(copy_address_range_state)`, and stack/brk/mmap/mprotect tracking callbacks.
- Client-described blocks use global `cgbs`, `cgb_used`, and `cgb_discards`. Creation allocates a slot, copies the user description with `VG_(strdup)`, and records an `ExeContext`; discard zeroes the slot and frees the description.
- Leak count requests write through caller-provided `UWord**` pointers using global leak totals such as `MC_(bytes_leaked)`, `MC_(bytes_indirect)`, `MC_(blocks_reachable)`, and `MC_(bytes_suppressed)`.
- Custom allocation requests mutate `MC_(malloc_list)` through allocation/free handlers and mark redzones noaccess when supplied.
- Mempool requests mutate `MC_(mempool_list)` through `MC_(create_mempool)`, `destroy`, `alloc`, `free`, `trim`, `move`, `change`, and `exists`.
- Address-error ignore ranges are changed through `modify_ignore_ranges`; finalization scans `gIgnoredAddressRanges` and warns for remaining `IAR_ClientReq` ranges.
- Origin state is stored in `OCacheLine` entries. Each 32-bit word has a 4-bit `descr` mask that says which bytes carry an origin, and a single `w32` origin tag shared by those bytes. Store helpers may clear descriptor bits for defined bytes, extend an existing origin when possible, or overwrite prior per-word origin information when multiple origins cannot be represented.
- `mc_post_clo_init` initializes `ocacheL1` and all `ocachesL2` buckets only when origin tracking is active; otherwise it asserts they remain null.
- Statistics output reads global counters for freelist size, sanity checks, auxiliary maps, SecMap counts, secondary vbit nodes, shadow memory size estimates, origin cache behavior, and NIA-to-ECU cache behavior.

## Dependencies

- Client request IDs come from `memcheck.h` and Valgrind core request definitions. Internal allocation validation depends on `AlignedAllocKind` and `struct AlignedAllocInfo` from `pub_tool_replacemalloc.h`, populated by replacement malloc/free/delete wrappers.
- Leak checking depends on `LeakCheckParams`, leak modes, reachedness bitsets, heuristic option globals, `MC_(detect_memory_leaks)`, and leak total globals maintained by `mc_leakcheck.c` and earlier Memcheck code.
- Allocation and mempool handling depend on APIs defined outside this chunk: `MC_(new_block)`, `MC_(handle_resizeInPlace)`, `MC_(handle_free)`, `MC_(create_mempool)`, and related mempool functions.
- Error reporting depends on `MC_(record_user_error)`, `MC_(record_overlap_error)`, `MC_(record_bad_alignment)`, `MC_(record_unsafe_zero_size)`, `MC_(record_size_mismatch_error)`, `MC_(record_align_mismatch_error)`, and tool error callbacks registered in `mc_pre_clo_init`.
- Origin helpers depend on origin-cache internals defined earlier in this file: `OCacheLine`, `find_OCacheLine`, `oc_line_offset`, `OC_W32S_PER_LINE`, `OC_PRECISION_STORE`, and assertion/stat counters.
- Tool registration depends on Valgrind core `VG_(needs_*)`, `VG_(track_*)`, `VG_(basic_tool_funcs)`, malloc replacement hooks, XML/stats/watchpoint APIs, and the final `VG_DETERMINE_INTERFACE_VERSION` macro.
- Platform behavior is conditional on `PERF_FAST_STACK`, `MC_PROFILE_MEMORY`, `VGO_solaris`, and `VG_WORDSIZE`.

## Risks And Invariants

- The chunk starts mid-monitor-command case. The switch selector, command parsing, and earlier monitor cases are outside the range, so the visible `vbits` output code cannot be fully interpreted in isolation.
- `mc_handle_client_request` relies on ABI-stable argument positions. Many cases cast raw `UWord` arguments to pointers or sizes without local validation beyond request-specific checks.
- `VG_USERREQ__COUNT_LEAKS` and `VG_USERREQ__COUNT_LEAK_BLOCKS` write through client pointers but rely on the public macros having pre-initialized those outputs to make them defined; the local comments explicitly call this out as an unresolved rough edge.
- The malloc-like redzone path marks `p - rzB` and `p + sizeB` noaccess without local overflow/underflow checks. Correctness depends on caller contract and lower-level shadow-memory range handling.
- Alignment validation intentionally encodes platform and API-specific rules. The comments note Illumos behavior and size-zero differences; changes here risk false positives or missed diagnostics for replacement allocator wrappers.
- The origin cache stores only one origin tag per 32-bit word. `OC_PRECISION_STORE` preserves information when the incoming origin matches the existing one, but conflicting origins force loss of previous origin detail.
- Misaligned origin loads/stores recursively split at fixed offsets. For example a misaligned 4-byte operation stores two 2-byte halves at `a` and `a + 2`; correctness depends on the smaller helpers handling any remaining crossing/alignment cases.
- `mc_print_stats` has an apparent invariant-check typo in the non-origin branch: the loop asserts `ocachesL2[1] == NULL` instead of indexing `i`. This still catches a non-null bucket 1 but would not directly assert other buckets in that loop.
- `mc_mark_unaddressable_for_watchpoint` does not preserve prior addressability or definedness. Its comment states it assumes watched memory was addressable and defined before insertion.
- Startup assertions hard-code assumptions about `sizeof(UWord)`, `sizeof(Addr)`, `MAX_PRIMARY_ADDRESS`, and `MASK()` values for 32-bit vs 64-bit builds; these are critical invariants for shadow-memory fast paths.

## Unresolved Cross-Chunk References

- The beginning of `handle_gdb_monitor_command`, including command tokenization and cases before `vbits`/`xtmemory`, is before line 6945.
- `mc_get_or_set_vbits_for_client`, `gdb_xb`, `is_mem_addressable`, `is_mem_defined_comprehensive`, and most memory-state mutation helpers are defined earlier in this same source file.
- Client block globals and `alloc_client_block()` are defined immediately before this chunk, but their broader reporting and address-description use require earlier/later code.
- Origin-cache layout, initialization, eviction, and `find_OCacheLine` behavior are defined before this chunk; this chunk only exposes the public helper operations over that cache.
- `MC_(instrument)` and `MC_(final_tidy)` are registered here but implemented outside this range, mainly in translation/instrumentation code.
- Leak checker implementation and final leak result accounting are outside this chunk, so the exact meaning of `bytes_dubious`, `bytes_indirect`, reachedness masks, and xtree leak output is only visible by following `MC_(detect_memory_leaks)`.
- Replacement allocator wrappers that construct `AlignedAllocInfo` and issue `_VG_USERREQ__MEMCHECK_VERIFY_ALIGNMENT` are outside this file range.
- The Valgrind core callback contracts for `VG_(track_*)`, `VG_(needs_*)`, and malloc replacement registration are external to Memcheck and not defined in this chunk.
