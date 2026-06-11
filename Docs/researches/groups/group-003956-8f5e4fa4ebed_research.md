## `sources/bpf-next/lib/842/842_compress.c`
- Purpose: software encoder for the kernel’s 842 compression format, exported as `sw842_compress()`. It packs template opcodes, literal/index payloads, an `END` marker, then a big-endian CRC32, and pads the stream to 8-byte alignment.
- Important symbols: `comp_ops` is the core template table mapping 8-byte input layouts to opcode IDs and parameter widths; `struct sw842_param` carries rolling input/output state plus 2/4/8-byte match caches and fixed-size hash tables; `add_bits()` is the bitstream writer with split-write handling near buffer boundaries; `process_next()` chooses the first matching template, falling back to the last template entry.
- Match/indexing design: per-width hash tables (`htable8/4/2`) track previously seen chunks via ring-style replacement in `update_hashtables()`. `check_template()` lazily resolves needed indices through `check_index()`/`find_index()`, so only the referenced widths are hashed per candidate template.
- Configuration/dependencies: depends on `842.h` for opcode constants/bit widths and on `842_debugfs.h` for optional template counters. Module parameter `strict` (`sw842_strict`) rejects non-8-byte input so output stays compatible with hardware decompressors that do not understand `OP_SHORT_DATA`.
- Integration role: built as `842_compress.o` when `CONFIG_842_COMPRESS` is enabled; exported GPL symbol suggests reuse by other kernel subsystems, not just local callers.
- Risks/study notes: hash nodes are statically sized from `I*_BITS`, so the workspace buffer size contract (`SW842_MEM_COMPRESS`) is critical. `repeat_count` handling is subtle because repeat encoding is 0-based and capped by `REPEAT_BITS_MAX`. Short trailing bytes are encoded only through `add_short_data_template()`, so interoperability depends on whether peer decoders support that template.

## `sources/bpf-next/lib/842/842_debugfs.h`
- Purpose: small shared helper/header that adds optional debugfs counters for both compressor and decompressor modules.
- Important symbols: module parameter `template_counts`; global atomics `template_count[]`, `template_repeat_count`, `template_zeros_count`, `template_short_data_count`, `template_end_count`; `sw842_debugfs_create()` and `sw842_debugfs_remove()`.
- Dependencies: requires `linux/debugfs.h`, `OPS_MAX`, and `MODULE_NAME`. It assumes inclusion from a `.c` file that defines `MODULE_NAME` differently for compress vs decompress.
- Integration role: both 842 modules include this header and conditionally call the create/remove helpers from their module init/exit paths. Counters are incremented inline in the codec fast paths.
- Risks/study notes: this header defines storage, not just declarations, so it is meant for one translation unit per module and would be unsafe to include broadly. Counter exposure depends on `debugfs_initialized()` and `CONFIG_DEBUG_FS` runtime availability.

## `sources/bpf-next/lib/842/842_decompress.c`
- Purpose: software decoder for 842-compressed streams, exported as `sw842_decompress()`. It consumes template opcodes until `OP_END`, then validates the appended big-endian CRC32 against the produced output.
- Important symbols: `decomp_ops` is the inverse template table used by `do_op()`; `next_bits()` is the bitstream reader with split-read handling; `do_data()` writes literal 2/4/8-byte chunks in big-endian form; `do_index()`/`__do_index()` replay earlier output through width-specific rolling FIFOs.
- State model: `struct sw842_param` only tracks bitstream cursor and output window, unlike the compressor’s hash-heavy state. The reference model is implicit in already-decoded output, with offsets normalized against `I2/I4/I8_FIFO_SIZE`.
- Configuration/dependencies: depends on `842.h` and optional counters in `842_debugfs.h`. Built under `CONFIG_842_DECOMPRESS`.
- Integration role: pairs with the compressor but is also designed to decode streams from other 842 producers as long as the format matches the shared constants in `842.h`.
- Risks/study notes: bounds checking is strict and returns `-ENOSPC`, `-EOVERFLOW`, or `-EINVAL` for malformed streams. `OP_REPEAT` requires a prior 8-byte block, so leading repeat opcodes are rejected. The decoder trusts opcode numbers enough to dispatch into `decomp_ops`, so consistency between `comp_ops` and `decomp_ops` is a key maintenance concern.

## `sources/bpf-next/lib/842/Makefile`
- Purpose: Kbuild entry for the 842 subdirectory.
- Important symbols/configuration: `obj-$(CONFIG_842_COMPRESS) += 842_compress.o` and `obj-$(CONFIG_842_DECOMPRESS) += 842_decompress.o`.
- Integration role: allows the compressor and decompressor to be built independently, even though `lib/Makefile` enters the `842/` subdir for either config.
- Study note: no shared object is listed here; `842_debugfs.h` is header-only support compiled into each module object.

## `sources/bpf-next/lib/Kconfig`
- Purpose: top-level library configuration menu for `lib/`, including the 842 codec toggles.
- Relevant entries here: `config 842_COMPRESS` and `config 842_DECOMPRESS` are independent tristates, each selecting `CRC32`. No prompt/help text is provided in this excerpt, so they are likely selected by other subsystems or exposed by symbol name only.
- Integration role: these symbols control both `lib/842/Makefile` object selection and the `lib/Makefile` subdirectory inclusion.
- Study note: the file also shows the broader compression ecosystem (`ZLIB`, `LZO`, `LZ4`, `ZSTD`, `XZ`), which places 842 alongside other generic kernel codec libraries rather than under a device-specific subsystem.

## `sources/bpf-next/lib/Kconfig.debug`
- Purpose: kernel debugging/testing configuration menu. It is not 842-specific but governs infrastructure that affects the provided files, especially `DEBUG_FS`, `DYNAMIC_DEBUG`, and many test/fault-injection options.
- Relevant entries for this subset: `DEBUG_FS` is required for the 842 debugfs counters to be useful at runtime; `DYNAMIC_DEBUG`/`DYNAMIC_DEBUG_CORE` control `pr_debug()` visibility, which both 842 codec files use heavily for trace output.
- ABI/tooling relevance: the debug info choice (`DEBUG_INFO_*`, compressed debug info, `DEBUG_INFO_BTF*`) affects emitted binary metadata and module tooling compatibility, including inspection of these library objects.
- Study note: this file explains why the 842 sources can keep verbose `pr_debug()` instrumentation without always paying runtime cost; activation is configuration- and runtime-controlled.

## `sources/bpf-next/lib/Makefile`
- Purpose: master Kbuild file for `lib/`, controlling object lists, subdirectories, per-file flags, sanitizer/coverage exceptions, and test objects.
- Relevant entries: `obj-$(CONFIG_842_COMPRESS) += 842/` and `obj-$(CONFIG_842_DECOMPRESS) += 842/` pull in the 842 subdir if either side is enabled. `obj-$(CONFIG_MEM_ALLOC_PROFILING) += alloc_tag.o`, `obj-y += argv_split.o`, `obj-$(CONFIG_GENERIC_LIB_ASHLDI3) += ashldi3.o`, `obj-$(CONFIG_GENERIC_LIB_ASHRDI3) += ashrdi3.o`, `obj-$(CONFIG_ASN1) += asn1_decoder.o`, and `obj-$(CONFIG_ASN1_ENCODER) += asn1_encoder.o` place the other visible files in the build.
- Integration role: shows these files are generic library/runtime support, not tied to one subsystem. It also highlights which ones are unconditional core objects versus feature-gated helpers.
- Study note: this file is the quickest map from Kconfig symbol to object file for the subset.

## `sources/bpf-next/lib/alloc_tag.c`
- Purpose: core of kernel memory-allocation profiling. It registers allocation codetags, exposes `/proc/allocinfo`, manages per-tag counters, and handles compressed/uncompressed page-tag reference schemes.
- Important symbols: `mem_alloc_profiling_key` and `mem_profiling_compressed` are static keys controlling runtime overhead; `alloc_tag_cttype` is the registered codetag type; `page_alloc_tagging_ops` hooks page extension initialization; `alloc_tag_init()` wires up procfs, module-tag VM space, and codetag registration.
- Module integration: under `CONFIG_MODULES`, the file maintains a separate executable-vmap-backed tag area for module sections via a maple tree (`mod_area_mt`), with reservation, alignment, cleanup, and replacement paths (`reserve_module_tags()`, `release_module_tags()`, `replace_module()`).
- Early boot/sysctl behavior: `early_param("sysctl.vm.mem_profiling", ...)` parses early boot enable/disable and optional `compressed` mode; a sysctl handler later exposes runtime toggling, except when profiling has been shut down or debug mode blocks writes.
- Dependencies: heavy interaction with codetag infrastructure, page extensions, procfs/seq_file, modules, maple tree, KASAN shadow allocation, static keys, and per-CPU allocation helpers. This is a deep MM/tooling integration point.
- Risks/study notes: many shutdown paths permanently disable profiling if addressability, alignment, or backing-memory assumptions fail. Compressed mode relies on `NR_UNUSED_PAGEFLAG_BITS`, so scaling with many kernel/module tags is constrained. The debug-only early-PFN tracking intentionally accepts a small race to avoid complexity.

## `sources/bpf-next/lib/argv_split.c`
- Purpose: utility for splitting a whitespace-delimited string into a NULL-terminated `argv` array, with paired `argv_free()`.
- Important symbols: `count_argc()` pre-counts arguments; `argv_split()` duplicates the source string with `kstrndup()`, rewrites whitespace to `'\0'`, and returns pointers into that single backing allocation; `argv_free()` expects the returned pointer shape and frees both the backing string and pointer array.
- Dependencies: uses core string/ctype/slab helpers and exports both symbols for other kernel code.
- Integration role: a small generic parser helper, suitable for sysctl/module-parameter style strings where quoting is explicitly unsupported.
- Risks/study notes: the API contract is slightly non-obvious because the returned pointer is offset by one slot from the original allocation; `argv_free()` compensates with `argv--`. No quote or escape handling is implemented, so callers must not expect shell-like parsing.

## `sources/bpf-next/lib/ashldi3.c`
- Purpose: libgcc-style helper implementing 64-bit arithmetic left shift on targets that need kernel-provided compiler runtime support.
- Important symbols: `__ashldi3(long long u, word_type b)` using `DWunion` from `linux/libgcc.h` to manipulate the high/low 32-bit halves.
- Integration role: built only under `CONFIG_GENERIC_LIB_ASHLDI3` and exported for linkage satisfaction from generated code or architecture support paths.
- Study note: logic splits on whether the shift crosses the 32-bit boundary (`bm = 32 - b`), with explicit carry propagation from low to high word. This is ABI/runtime support code, not a normal subsystem API.

## `sources/bpf-next/lib/ashrdi3.c`
- Purpose: libgcc-style helper implementing 64-bit arithmetic right shift with sign extension.
- Important symbols: `__ashrdi3(long long u, word_type b)`, also based on `DWunion`.
- Integration role: selected by `CONFIG_GENERIC_LIB_ASHRDI3`; exported for compiler runtime needs.
- Risks/study notes: the `bm <= 0` path explicitly sign-fills `w.s.high` from `uu.s.high >> 31`, then shifts the former high word into low. As with `ashldi3.c`, correctness here matters at ABI/runtime level because generated code may assume exact libgcc semantics.

## `sources/bpf-next/lib/asn1_decoder.c`
- Purpose: bytecode-driven ASN.1 BER/DER/CER decoder used with machine/action tables produced by `asn1_compiler`.
- Important symbols: `asn1_op_lengths[]` defines encoded instruction sizes; `asn1_find_indefinite_length()` scans nested indefinite-length objects; `asn1_ber_decoder()` interprets decoder bytecode, tracks constructed-object nesting and jump targets, and dispatches semantic callbacks through `decoder->actions`.
- Execution model: the decoder is effectively a tiny VM. It maintains a constructed-type stack (`cons_*_stack`) and jump stack, advances over encoded tags/lengths, and handles conditional match/skip/jump/action opcodes plus end-of-sequence/set variants.
- Dependencies: `linux/asn1_decoder.h` and `linux/asn1_ber_bytecode.h` define the instruction set and decoder object layout. Action callbacks are external and file-format specific.
- Risks/study notes: explicit limits are documented in-code: `datalen <= 65535`, constructed depth 10, jump depth 10, and no support for long-form tags. Error paths collapse to `-EBADMSG` after internal diagnostics, so callers get a clean parse-failure signal but not a rich structured error.

## `sources/bpf-next/lib/asn1_encoder.c`
- Purpose: small set of ASN.1 encoding primitives for positive integers, OIDs, lengths, context-specific tags, octet strings, sequences, and booleans.
- Important symbols: `asn1_encode_integer()`, `asn1_encode_oid()`, `asn1_encode_tag()`, `asn1_encode_octet_string()`, `asn1_encode_sequence()`, `asn1_encode_boolean()`, plus internal `asn1_encode_length()` and `asn1_encode_oid_digit()`.
- API pattern: functions take `[data, end_data)` bounds and return the next write pointer or `ERR_PTR(-EINVAL)`. `asn1_encode_tag()` and `asn1_encode_sequence()` support a two-pass “encode in place / recode when length known” pattern using `NULL` payloads and negative or later-known lengths.
- Dependencies: uses tag-construction helpers/macros from `linux/asn1_encoder.h`; this is a generic encoder library, enabled by `CONFIG_ASN1_ENCODER`.
- Risks/study notes: functionality is intentionally limited. Integer encoding only supports non-negative values; explicit/context tags only handle short-form tags `<= 30`; `asn1_encode_length()` only supports up to 24-bit lengths and warns beyond that. The code is careful about bounds but callers must manage staged encoding correctly for the in-place recode flow.
