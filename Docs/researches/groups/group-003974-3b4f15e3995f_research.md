## `sources/bpf-next/lib/fonts/font_ter16x32.c`
- Purpose: defines one built-in bitmap console font, `TER16x32`, as static glyph data plus a `struct font_desc` descriptor.
- Important symbols: `FONTDATAMAX` fixes the backing blob size at 16384 bytes; `fontdata_ter16x32` stores raw glyph bytes; `font_ter_16x32` publishes metadata (`idx`, name, `width = 16`, `height = 32`, `charcount = 256`).
- Dependencies: `font.h` supplies `struct font_data`, `struct font_desc`, and the `TER16x32_IDX` enum; `linux/module.h` is included for normal kernel object integration.
- Integration role: this file is pure data; it becomes selectable through the font registry in `fonts.c` when `CONFIG_FONT_TER16x32` is enabled.
- Risks: there is no runtime validation here, so correctness depends on the blob size matching the declared geometry and character count; corruption would surface as bad glyph rendering, not a local error.
- Study notes: comments like `/* 65 */` mark glyph indices/code points; the only logic is the architecture-specific `.pref` value (`5` on `__sparc__`, `-1` otherwise), which feeds default-font selection.

## `sources/bpf-next/lib/fonts/fonts.c`
- Purpose: shared console-font infrastructure for importing/exporting font bitmaps, reference-managing user-provided font data, and choosing registered built-in fonts.
- Important symbols: `REFCOUNT(fd)`, `FNTSIZE(fd)`, and `FNTSUM(fd)` encode metadata in words preceding `font_data_t`; `font_data_import()`, `font_data_get()`, `font_data_put()`, `font_data_export()`, `find_font()`, and `get_default_font()` are the main APIs.
- Dependencies: uses kernel allocation/overflow helpers, `font.h`, and architecture conditionals like `__mc68000__`; the built-in font registry is assembled from `CONFIG_FONT_*` options.
- Integration role: bridges raw `struct console_font` data from userspace/fbcon into the kernel’s internal `font_data_t` layout, and exposes the built-in font table used by console backends.
- Risks: reference counting is plain integer mutation, so callers must provide exclusion; internal fonts are detected by `REFCOUNT == 0`, so equality intentionally rejects internal-vs-imported data even if bytes match; `font_data_export()` trusts caller-provided geometry after basic bounds checks.
- Study notes: `font_data_import()` strips per-glyph vertical padding (`vpitch`) while preserving actual glyph pitch; `get_default_font()` is a scoring heuristic based on font preference, resolution, supported dimensions, and a few architecture quirks.

## `sources/bpf-next/lib/fw_table.c`
- Purpose: generic parser for ACPI and ACPI-like firmware tables with heterogeneous subtable header layouts.
- Important symbols: `enum acpi_subtable_type`, `struct acpi_subtable_entry`, helper accessors like `acpi_get_entry_type()` / `acpi_get_entry_length()`, the core walker `acpi_parse_entries_array()`, and wrapper `cdat_table_parse()`.
- Dependencies: ACPI type definitions from `<linux/acpi.h>`, firmware table abstractions from `<linux/fw_table.h>`, endian conversion for CDAT lengths, and handler descriptors `struct acpi_subtable_proc`.
- Integration role: centralizes “walk subtables and dispatch by type” logic so ACPI/CDAT clients only provide handlers and root-table offsets.
- Risks: parser correctness depends on caller-supplied `table_size` and handler-side validation; a zero `entry_len` is explicitly trapped to avoid infinite loops; diagnostics use `proc->id` in warnings/errors, which is only clearly correct for single-proc cases.
- Study notes: CDAT uses little-endian length fields and separate header structs, so the file abstracts both table-length and subtable-length extraction; `call_handler()` supports either a no-arg handler or a handler with caller `arg`.

## `sources/bpf-next/lib/genalloc.c`
- Purpose: lockless bitmap-based allocator for special-purpose memory pools outside normal `kmalloc`/page alloc paths.
- Important symbols: low-level atomic bitmap helpers `set_bits_ll()` / `clear_bits_ll()` and `bitmap_set_ll()` / `bitmap_clear_ll()`; pool lifecycle APIs `gen_pool_create()`, `gen_pool_add_owner()`, `gen_pool_destroy()`; allocation/free paths `gen_pool_alloc_algo_owner()` and `gen_pool_free_owner()`; placement algorithms such as `gen_pool_first_fit`, `gen_pool_first_fit_align`, `gen_pool_fixed_alloc`, and `gen_pool_best_fit`.
- Dependencies: RCU list traversal, atomic counters, bitmap helpers, devres/device-tree integration, and `struct gen_pool` / `struct gen_pool_chunk` from `<linux/genalloc.h>`.
- Integration role: used by subsystems that manage device memory, reserved carveouts, DMA-capable regions, or uncached pools while still needing generic allocation semantics.
- Risks: lockless operation can livelock under contention; NMI safety depends on `CONFIG_ARCH_HAVE_NMI_SAFE_CMPXCHG`; `gen_pool_destroy()` uses `BUG_ON()` if any bits remain allocated; address validity checks in free paths are fatal on misuse.
- Study notes: chunks are linked under `pool->lock` but read via RCU, and free space is tracked separately with `chunk->avail`; the file also exposes managed-device creation (`devm_gen_pool_create`) and phandle lookup (`of_gen_pool_get`).

## `sources/bpf-next/lib/generic-radix-tree.c`
- Purpose: sparse, page-granular radix storage for arbitrary byte-addressed objects, with on-demand node allocation.
- Important symbols: `__genradix_ptr()` lookup, `__genradix_ptr_alloc()` allocating lookup/growth path, iterator helpers `__genradix_iter_peek()` and `_peek_prev()`, `__genradix_prealloc()`, and `__genradix_free()`.
- Dependencies: generic radix types/macros from `<linux/generic-radix-tree.h>`, atomic/cmpxchg primitives, `ilog2`, and node alloc/free helpers defined by the genradix layer.
- Integration role: provides the out-of-line implementation for generic-radix APIs used as sparse arrays or expandable object stores in other subsystems.
- Risks: concurrency is handled with lockless cmpxchg-based publication, so callers rely on the header’s memory-ordering model; failed preallocation leaves a partially grown tree; free is whole-tree only.
- Study notes: the root pointer encodes both node address and tree depth; `__genradix_ptr_alloc()` can consume a caller-supplied preallocated node to avoid allocation in critical paths; iterator code restarts when the current traversal path becomes invalid.

## `sources/bpf-next/lib/glob.c`
- Purpose: minimal shell-style glob matcher exported to kernel users.
- Important symbols: `glob_match()` only.
- Dependencies: `<linux/glob.h>` for prototype/type exposure and module/export infrastructure.
- Integration role: intended for simple denylist/allowlist pattern matching where full pathname semantics or regex support are unnecessary.
- Risks: runtime is worst-case quadratic because matching uses local backtracking against the most recent `*`; malformed `[` classes degrade to literal matching rather than erroring.
- Study notes: supported metacharacters are `?`, `*`, `[ ... ]`, and `\`; character-class negation is glob-style `!`, not regex-style `^`; unlike shell pathname globbing, `/` and leading `.` are not special.

## `sources/bpf-next/lib/group_cpus.c`
- Purpose: partition CPUs into groups that are balanced while preserving locality across NUMA nodes, SMT siblings, and optionally clusters.
- Important symbols: `group_cpus_evenly()` is the public API; helpers include `grp_spread_init_one()`, `alloc_groups_to_nodes()`, `alloc_nodes_groups()`, `assign_cpus_to_groups()`, and `__try_group_cluster_cpus()`.
- Dependencies: CPU topology APIs (`topology_sibling_cpumask()`, `topology_cluster_cpumask()`), NUMA node helpers, `cpumask` operations, sorting, and hotplug-visible masks like `cpu_present_mask`.
- Integration role: builds affinity masks for consumers that want even spreading without blindly scattering CPUs across topology boundaries.
- Risks: output is best-effort and may use fewer groups than requested if CPU count is smaller; logic relies on topology masks being sensible; several impossible-state checks use `WARN_ON_ONCE`.
- Study notes: the algorithm is two-stage: spread present CPUs first, then remaining possible-but-not-present CPUs; within a node it prefers siblings early, and if cluster topology is usable it groups at cluster granularity before falling back to node-level spreading; the non-SMP build collapses everything into group 0.

## `sources/bpf-next/lib/hexdump.c`
- Purpose: common hex/binary conversion and formatted hexdump helpers.
- Important symbols: exported digit tables `hex_asc` / `hex_asc_upper`; converters `hex_to_bin()`, `hex2bin()`, `bin2hex()`; formatter `hex_dump_to_buffer()`; logger `print_hex_dump()` under `CONFIG_PRINTK`.
- Dependencies: character classification, unaligned access helpers, formatting helpers like `hex_byte_pack()`, and printk when enabled.
- Integration role: used widely for debug output, parsing hex strings, and serializing binary blobs into printable form.
- Risks: `hex_dump_to_buffer()` silently normalizes unsupported `rowsize` or `groupsize` values; grouped formatting assumes caller-provided buffer is large enough for the desired truncation semantics; printable ASCII classification is locale-free kernel logic.
- Study notes: `hex_to_bin()` is intentionally branchless/data-independent for key-material parsing; `hex_dump_to_buffer()` returns the would-have-been-written length on truncation, matching `snprintf`-style semantics.

## `sources/bpf-next/lib/hweight.c`
- Purpose: software fallbacks for Hamming weight (population count) on 8/16/32/64-bit values.
- Important symbols: `__sw_hweight8()`, `__sw_hweight16()`, `__sw_hweight32()`, `__sw_hweight64()`.
- Dependencies: bit-width macros such as `BITS_PER_LONG` and optional `CONFIG_ARCH_HAS_FAST_MULTIPLIER`.
- Integration role: supplies generic popcount implementations for architectures or call sites that do not use specialized instructions.
- Risks: implementation is compile-time specialized by word size, so unsupported `BITS_PER_LONG` values would not produce a meaningful 64-bit path; otherwise logic is straight bit-hack arithmetic with no dynamic state.
- Study notes: the fast-multiplier variants use the standard parallel bit-count reduction followed by multiply-and-shift; the non-multiplier variants continue reduction with adds.

## `sources/bpf-next/lib/idr.c`
- Purpose: implements both IDR (ID-to-pointer map) and IDA (ID allocator without pointer payload) on top of radix tree / XArray primitives.
- Important symbols: IDR APIs `idr_alloc_u32()`, `idr_alloc()`, `idr_alloc_cyclic()`, `idr_remove()`, `idr_find()`, `idr_for_each()`, `idr_get_next[_ul]()`, `idr_replace()`; IDA APIs `ida_alloc_range()`, `ida_find_first_range()`, `ida_free()`, `ida_destroy()`.
- Dependencies: radix tree iteration/tagging for IDR, XArray state machine (`XA_STATE`, marks, value entries) for IDA, plus caller-provided locking for IDR writers.
- Integration role: kernel-wide generic ID management layer; IDR is for pointer association, IDA is a more memory-efficient pure ID bitmap allocator.
- Risks: IDR functions assume external synchronization for modifications; several misuse paths warn or return `ERR_PTR`; IDA uses value-entry and bitmap-entry encodings, so callers must not depend on storage representation; off-by-one semantics differ (`idr_alloc()` end is exclusive, `idr_alloc_u32()` max is inclusive).
- Study notes: `idr_base` is subtracted/added around all lookups; `idr_alloc_u32()` updates `*nextid` before publishing the pointer to avoid exposing uninitialized in-object IDs; IDA optimizes small low-bit allocations by storing bits directly in XArray value entries before expanding to a full bitmap object.

## `sources/bpf-next/lib/inflate.c`
- Purpose: legacy in-kernel gzip/deflate decompressor, including Huffman-table construction, block decoding, gzip header parsing, and CRC/length verification.
- Important symbols: Huffman entry `struct huft`; table builder/free `huft_build()` / `huft_free()`; decode stages `inflate_codes()`, `inflate_stored()`, `inflate_fixed()`, `inflate_dynamic()`, `inflate_block()`, `inflate()`; gzip wrapper `gunzip()`; CRC setup `makecrc()`.
- Dependencies: external decompressor environment from `gzip.h` (`get_byte()`, `flush_window()`, `bytes_out`, `window`, memory pointers, etc.), optional `kmalloc` when `NO_INFLATE_MALLOC`, and architecture watchdog hook `ARCH_HAS_DECOMP_WDOG`.
- Integration role: low-level decompression engine for compressed kernel or init data where zlib proper may be unavailable or too heavy.
- Risks: old hand-rolled code uses extensive globals, gotos, and manual memory management; malformed input maps to small integer error codes; fixed assumptions like 32 KiB sliding window and gzip method 8 are hard-coded.
- Study notes: bitstream decoding is macro-driven through `NEEDBITS` / `DUMPBITS`; dynamic Huffman blocks are built from on-stream code-length trees; `gunzip()` validates gzip flags, skips optional fields, then checks both CRC32 and uncompressed byte count.

## `sources/bpf-next/lib/interval_tree.c`
- Purpose: instantiates the generic interval-tree template for `struct interval_tree_node` and optionally provides span/hole iteration helpers.
- Important symbols: macro instantiation via `INTERVAL_TREE_DEFINE(...)` exports `interval_tree_insert()`, `interval_tree_remove()`, `interval_tree_subtree_search()`, `interval_tree_iter_first()`, and `interval_tree_iter_next()`; under `CONFIG_INTERVAL_TREE_SPAN_ITER`, span helpers `interval_tree_span_iter_first()`, `_next()`, and `_advance()`.
- Dependencies: generic interval-tree template machinery and `rb_root_cached`.
- Integration role: thin adapter layer that turns the macro-generated generic implementation into the concrete kernel interval-tree API.
- Risks: span iteration depends on sorted interval traversal and treats `last + 1 == next->start` as contiguous; callers must use the same interval semantics as the core tree (`start`/`last` inclusive).
- Study notes: span mode alternates between “used” spans and “hole” spans across a requested index range, collapsing overlapping/adjacent nodes into a single used run.

## `sources/bpf-next/lib/interval_tree_test.c`
- Purpose: loadable self-test and microbenchmark module for interval-tree behavior and performance.
- Important symbols: module parameters `nnodes`, `perf_loops`, `nsearches`, `search_loops`, `search_all`, `max_endpoint`, `seed`; test routines `basic_check()`, `search_check()`, `intersection_range_check()`, and optional `span_iteration_check()`.
- Dependencies: interval-tree API, PRNG state, bitmaps, cycle counter (`get_cycles()`), and maple tree comparison logic when `CONFIG_INTERVAL_TREE_SPAN_ITER` is enabled.
- Integration role: validation harness, not production logic; it stress-tests insertion/removal, point/range iteration correctness, and span iteration against an independent maple-tree model.
- Risks: this is benchmark-style test code, so timings are environment-sensitive; assertions are mostly `WARN_ON_ONCE`; module init deliberately returns `-EAGAIN` to unload immediately after running.
- Study notes: `init()` randomizes inclusive `[start,last]` intervals with `a <= b`; correctness checks compare iterator output against brute-force bitmap marking; span iteration uses `mtree_store_range()` plus maple-tree walking as the oracle.
