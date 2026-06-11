## `sources/binutils-gdb/libiberty/d-demangle.c`
- Purpose: D language symbol demangler for libiberty; exported entry point is `dlang_demangle`.
- Important symbols/configuration: custom `string` builder helpers; `struct dlang_info` tracks source start and backref recursion guard; major parsers include `dlang_parse_mangle`, `dlang_parse_qualified`, `dlang_type`, `dlang_function_type`, `dlang_parse_template`, and `dlang_value`. `TEMPLATE_LENGTH_UNKNOWN` handles template names with unknown encoded length.
- Dependencies/integration: uses `safe-ctype.h`, `demangle.h`, and libiberty allocation macros (`XNEWVEC`, `XRESIZEVEC`, `XDELETEVEC`). It is a standalone recursive-descent parser for D mangling syntax, including back references, templates, tuples, literals, calling conventions, and compiler-generated magic names.
- Risks/study notes: heavy recursion and pointer arithmetic make malformed-input handling critical; many helpers return `NULL` on parse failure and rely on callers to stop cleanly. Back-reference handling uses `last_backref` to avoid recursive loops. Worth studying the reordering in `dlang_function_type` and the distinction between identifier backrefs vs type backrefs.

## `sources/binutils-gdb/libiberty/dwarfnames.c`
- Purpose: generates DWARF numeric-to-name lookup functions from `dwarf2.def`.
- Important symbols/configuration: macro metaprogramming builds `get_DW_TAG_name`, `get_DW_FORM_name`, `get_DW_AT_name`, `get_DW_OP_name`, `get_DW_ATE_name`, `get_DW_CFA_name`, `get_DW_IDX_name`, and `get_DW_UT_name`.
- Dependencies/integration: depends on `dwarf2.h` and `dwarf2.def`; this is a codegen-at-compile-time pattern rather than hand-maintained switch tables. Duplicate macros (`DW_*_DUP`) are intentionally ignored here.
- Risks/study notes: behavior is only as complete as `dwarf2.def`; unknown values return `0` rather than a fallback string. This file is low-risk but ABI-relevant for debugger/diagnostic output consistency.

## `sources/binutils-gdb/libiberty/dyn-string.c`
- Purpose: mutable heap-backed string abstraction with explicit capacity and length.
- Important symbols/configuration: `dyn_string_init/new/delete/release/resize/clear`, plus copy/insert/append/substr/equality helpers. `RETURN_ON_ALLOCATION_FAILURE` changes API behavior from aborting allocator wrappers to returning failure and sometimes deleting the destination object.
- Dependencies/integration: uses `libiberty.h` allocation helpers when not in failure-return mode and `dyn-string.h` for the public type. Intended as a reusable portability utility across GNU tools.
- Risks/study notes: position arguments are trusted; some misuse leads to `abort()` rather than graceful error. `dyn_string_resize` doubles capacity only upward and can free `ds` on allocation failure under one build mode, which callers must understand.

## `sources/binutils-gdb/libiberty/fdmatch.c`
- Purpose: checks whether two open file descriptors refer to the same file.
- Important symbols/configuration: single function `fdmatch`; compares `fstat` results on `st_dev` and `st_ino`.
- Dependencies/integration: requires POSIX-style `fstat` and `struct stat`; documented as useful when matching inherited or proc-derived FDs to named files.
- Risks/study notes: correctness depends on filesystem semantics; comments already note network/filesystem caveats. No special handling for platform oddities beyond device/inode comparison.

## `sources/binutils-gdb/libiberty/ffs.c`
- Purpose: fallback implementation of `ffs`, returning the 1-based position of the least-significant set bit.
- Important symbols/configuration: single loop shifting right until bit 0 is set.
- Dependencies/integration: no headers or libiberty dependencies; pure compatibility shim.
- Risks/study notes: only operates on `int`, so semantics match old libc expectations rather than wider types.

## `sources/binutils-gdb/libiberty/fibheap.c`
- Purpose: Fibonacci heap implementation supporting insert, union, extract-min, decrease-key-like replacement, delete, and traversal primitives.
- Important symbols/configuration: public operations include `fibheap_new`, `fibheap_insert`, `fibheap_union`, `fibheap_extract_min`, `fibheap_replace_key_data`, `fibheap_delete_node`, `fibheap_delete`; internal mechanics include `fibheap_consolidate`, `fibheap_link`, `fibheap_cut`, `fibheap_cascading_cut`, and circular-list helpers `fibnode_insert_after/remove`. `FIBHEAPKEY_MIN` is a delete sentinel.
- Dependencies/integration: relies on `fibheap.h` struct layout and libiberty allocators. Intended for algorithms needing amortized-efficient priority queue operations.
- Risks/study notes: implementation only supports key decreases; increasing a key returns `NULL` rather than restructuring. Structural integrity depends on circular doubly linked lists and degree bookkeeping; `fibheap_delete_node` assumes forced-min succeeded and aborts if not.

## `sources/binutils-gdb/libiberty/filedescriptor.c`
- Purpose: portability helper to test whether an integer file descriptor is valid.
- Important symbols/configuration: `is_valid_fd` chooses among `_get_osfhandle`, `fcntl(fd, F_GETFD)`, or `dup2(fd, fd)` depending on platform macros.
- Dependencies/integration: uses `config.h`, `ansidecl.h`, `libiberty.h`, optional `<fcntl.h>`, and Windows headers on `_WIN32`.
- Risks/study notes: the fallback `dup2(fd, fd) < 0` path is crude and platform-sensitive. Return value is existence-oriented, not access-mode-aware.

## `sources/binutils-gdb/libiberty/filename_cmp.c`
- Purpose: filesystem-aware filename compare/hash/equality helpers for libiberty hash tables and path logic.
- Important symbols/configuration: `filename_cmp`, `filename_ncmp`, `filename_hash`, `filename_eq`, `canonical_filename_eq`; behavior changes under `HAVE_DOS_BASED_FILE_SYSTEM` and `HAVE_CASE_INSENSITIVE_FILE_SYSTEM`.
- Dependencies/integration: uses `filenames.h`, `safe-ctype.h`, `libiberty.h`, and `lrealpath`. Hashing normalizes `\` to `/` and lowercases, matching the equality semantics.
- Risks/study notes: `canonical_filename_eq` allocates canonical paths and assumes `lrealpath` succeeds or returns a fallback string. Core compare functions do not resolve symlinks or normalize `.`/`..`; only spelling-level normalization is done.

## `sources/binutils-gdb/libiberty/floatformat.c`
- Purpose: bidirectional conversion and validation for many target floating-point encodings used by GDB/binutils.
- Important symbols/configuration: a large set of `const struct floatformat` descriptors for IEEE, VAX, i387 extended, ARM extended, IA64 spill, IBM long double, and bfloat16. Core helpers are `get_field`, `put_field`, `mant_bits_set`, `floatformat_to_double`, `floatformat_from_double`, and `floatformat_is_valid`; some formats provide custom validators such as `floatformat_i387_ext_is_valid` and `floatformat_ibm_long_double_is_valid`.
- Dependencies/integration: depends on `floatformat.h` descriptor definitions and math functions like `ldexp`/`frexp`. This is ABI/binary-tooling-critical because it interprets raw target-memory encodings.
- Risks/study notes: many conversions intentionally collapse rich NaN distinctions into host `NAN`; split formats only partially model full precision. Bit numbering is in big-endian bit order regardless of byte order, so `get_field`/`put_field` are the key study points.

## `sources/binutils-gdb/libiberty/fnmatch.c`
- Purpose: fallback/glibc-derived glob matcher implementing `?`, `*`, bracket classes, escapes, and several POSIX/GNU flags.
- Important symbols/configuration: single `fnmatch` implementation guarded out on GNU libc builds; respects `FNM_CASEFOLD`, `FNM_FILE_NAME`, `FNM_PERIOD`, `FNM_NOESCAPE`, and `FNM_LEADING_DIR`.
- Dependencies/integration: uses `<fnmatch.h>` and `safe-ctype.h`; recursive call occurs in `*` handling.
- Risks/study notes: recursion on `*` can be expensive on adversarial patterns. Character-class handling is old and byte-oriented, not locale/Unicode aware.

## `sources/binutils-gdb/libiberty/fopen_unlocked.c`
- Purpose: wrappers that disable stdio stream locking when the platform supports caller-managed locking.
- Important symbols/configuration: `unlock_stream`, `unlock_std_streams`, `fopen_unlocked`, `fdopen_unlocked`, `freopen_unlocked`; all funnel through `unlock_1`, which uses `__fsetlocking(..., FSETLOCKING_BYCALLER)` when available.
- Dependencies/integration: depends on `stdio_ext.h` feature detection and standard stdio routines. This is an optimization/behavior shim around libc streams.
- Risks/study notes: disabling locking is only safe when callers ensure single-threaded or externally synchronized access. On unsupported hosts these become near-no-op wrappers.

## `sources/binutils-gdb/libiberty/getcwd.c`
- Purpose: emulates `getcwd` using legacy `getwd`.
- Important symbols/configuration: allocates when `buf == NULL`, enforces a caller-provided `len`, uses local `ourbuf[MAXPATHLEN]`, sets `errno` to `ERANGE` or `ENOMEM`.
- Dependencies/integration: relies on `getwd`, `malloc`, and `strcpy`; intended only for hosts lacking a native `getcwd`.
- Risks/study notes: inherits `getwd` limitations and fixed-size local buffer assumptions. The implementation copies into a buffer of size `len` but only checks path length against `len`, not whether `MAXPATHLEN` was sufficient to obtain the path in the first place.

## `sources/binutils-gdb/libiberty/getopt.c`
- Purpose: GNU-style `getopt` with permutation, `POSIXLY_CORRECT`, optional arguments, and long-option engine support via `_getopt_internal`.
- Important symbols/configuration: public globals `optarg`, `optind`, `opterr`, `optopt`, `__getopt_initialized`; ordering modes `REQUIRE_ORDER`, `PERMUTE`, `RETURN_IN_ORDER`; helpers `exchange` and `_getopt_initialize`. `GETOPT_INTERFACE_VERSION` can elide this code on compatible glibc.
- Dependencies/integration: includes `getopt.h`; `getopt1.c` calls `_getopt_internal` for long options. Supports `_LIBC`-specific nonoption flags integration with bash.
- Risks/study notes: mutates `argv` order under `PERMUTE`, which is observable to callers. Error reporting and some branches are old libc-derived codepaths with many conditional-compilation variants; understanding `nextchar`, `first_nonopt`, and `last_nonopt` is key.

## `sources/binutils-gdb/libiberty/getopt1.c`
- Purpose: exposes `getopt_long` and `getopt_long_only` on top of `_getopt_internal`.
- Important symbols/configuration: tiny wrapper file with the same interface-version elision logic as `getopt.c`.
- Dependencies/integration: depends directly on `getopt.h` and the `_getopt_internal` symbol from `getopt.c`.
- Risks/study notes: behavior is wholly defined by `_getopt_internal`; this file is mainly ABI glue.

## `sources/binutils-gdb/libiberty/getpagesize.c`
- Purpose: compatibility implementation of `getpagesize` for non-native hosts, including a VMS-specific path.
- Important symbols/configuration: compile-time cascade prefers `sysconf(_SC_PAGESIZE)`, then `PAGESIZE`, `EXEC_PAGESIZE`, `NBPG*CLSIZE`, `NBPC`, else `4096`; VMS uses `lib$getsyi(SYI$_PAGE_SIZE)`.
- Dependencies/integration: depends heavily on host configuration macros from `config.h`.
- Risks/study notes: fallback values are explicitly approximate. Semantics may differ from actual hardware or kernel allocation granularity on old/odd hosts.

## `sources/binutils-gdb/libiberty/getpwd.c`
- Purpose: cached current-working-directory helper that prefers `$PWD` when it matches `.`.
- Important symbols/configuration: `getpwd` caches both success (`pwd`) and failure (`failure_errno`); on POSIX-ish hosts it validates `$PWD` with `stat`, otherwise falls back to repeated `getcwd` with exponentially growing buffers.
- Dependencies/integration: uses `libiberty` allocators, `stat`, `getenv`, `getcwd/getwd`, and many host macros.
- Risks/study notes: cache assumes no intervening `chdir`, which is documented but easy to violate. Failure is also cached, so transient errors may persist for the process lifetime.

## `sources/binutils-gdb/libiberty/getruntime.c`
- Purpose: returns process runtime in microseconds, preferring CPU time over wall-clock time.
- Important symbols/configuration: `get_run_time` selects `getrusage`, then `times`, then `clock`; `GNU_HZ` is derived from `_SC_CLK_TCK`, `HZ`, or `CLOCKS_PER_SEC`.
- Dependencies/integration: conditional inclusion of `<sys/resource.h>`, `<sys/times.h>`, and `<time.h>` based on host capabilities.
- Risks/study notes: precision and semantics vary by backend. The `clock()` fallback can underrepresent or approximate elapsed execution time depending on libc/platform behavior.

## `sources/binutils-gdb/libiberty/gettimeofday.c`
- Purpose: simple fallback `gettimeofday` built on `time`.
- Important symbols/configuration: requires `tz == NULL`, sets `tv_usec = 0`, and aborts if timezone argument is non-null.
- Dependencies/integration: uses `time()` and `struct timeval`; intended only where a real `gettimeofday` is absent.
- Risks/study notes: microsecond resolution is fake, so callers expecting subsecond precision will get degraded behavior. The `abort()` on non-NULL timezone is a hard incompatibility with some older call sites.

## `sources/binutils-gdb/libiberty/hashtab.c`
- Purpose: expandable open-addressed hash table with deletion markers, custom allocators, string/pointer hash helpers, and traversal APIs.
- Important symbols/configuration: creation APIs `htab_create*`, lookup APIs `htab_find*` and `htab_find_slot*`, deletion APIs `htab_remove_elt*`/`htab_clear_slot`, maintenance APIs `htab_empty`, `htab_delete`, `htab_traverse*`, stats via `htab_collisions`. Uses prime-sized tables from `prime_tab`, primary/secondary probes `htab_mod` and `htab_mod_m2`, and sentinel entries `HTAB_EMPTY_ENTRY` / `HTAB_DELETED_ENTRY`.
- Dependencies/integration: depends on `hashtab.h` and libiberty allocator conventions; also exports `htab_hash_string`, `htab_eq_string`, and `iterative_hash` for general use.
- Risks/study notes: deletion uses tombstones, so performance depends on periodic expansion/rehash. The double-hashing math is optimized for 32-bit `hashval_t` when `UNSIGNED_64BIT_TYPE` exists; otherwise modulo division is used. Critical study points are occupancy thresholds and the `find_slot` contract around insertion vs no-insert.

## `sources/binutils-gdb/libiberty/hex.c`
- Purpose: initialized lookup table for hex-digit classification/value extraction.
- Important symbols/configuration: exports `_hex_value` table and `hex_init`; on ASCII hosts the table is compile-time constant, otherwise initialized at runtime. Assumes `EOF == -1`.
- Dependencies/integration: works with macros from `libiberty.h`/`safe-ctype.h` such as `hex_p`/`hex_value` consumers.
- Risks/study notes: callers on non-ASCII hosts must ensure `hex_init` ran before use. The hard `#error` on nonstandard `EOF` is a build-time portability constraint.

## `sources/binutils-gdb/libiberty/index.c`
- Purpose: obsolete compatibility stub for `index`.
- Important symbols/configuration: `index` forwards directly to `strchr`.
- Dependencies/integration: no libiberty internals; just fills a libc gap.
- Risks/study notes: minimal risk, but this exists solely for old source compatibility.

## `sources/binutils-gdb/libiberty/insque.c`
- Purpose: public-domain implementations of `insque` and `remque` for doubly linked queues.
- Important symbols/configuration: assumes target nodes start with `q_forw` and `q_back`; local `struct qelem` matches the required prefix layout.
- Dependencies/integration: no headers or safety checks; intended as a libc replacement on systems missing these routines.
- Risks/study notes: assumes `pred->q_forw` is valid and queue links are already well-formed. No support for inserting into empty/sentinel-less queues without external setup.

## `sources/binutils-gdb/libiberty/lbasename.c`
- Purpose: libiberty-owned basename helpers that avoid libc basename quirks and preserve pointer-within-input semantics.
- Important symbols/configuration: `unix_lbasename`, `dos_lbasename`, and dispatching `lbasename`; DOS version skips drive prefixes and accepts both slash styles.
- Dependencies/integration: uses `safe-ctype.h` and `filenames.h` separator macros.
- Risks/study notes: intentionally returns the empty suffix after a trailing separator rather than normalizing to `"."` or stripping it. Consumers needing canonical behavior must add their own normalization.

## `sources/binutils-gdb/libiberty/ldirname.c`
- Purpose: malloc-returning dirname counterpart to `lbasename`.
- Important symbols/configuration: macro-generated `dos_ldirname` and `unix_ldirname`; `ldirname` dispatches on filesystem type. It copies the prefix before the basename and trims one trailing separator.
- Dependencies/integration: depends on `lbasename` behavior, `filenames.h`, separator macros, and libc `malloc`/`memcpy`.
- Risks/study notes: unlike POSIX `dirname`, paths without separators return an empty string, not `"."`. Memory ownership is always with the caller.

## `sources/binutils-gdb/libiberty/lrealpath.c`
- Purpose: canonical-path helper with more predictable fallback behavior than raw `realpath`.
- Important symbols/configuration: strategy order is fixed-buffer `realpath`, then `canonicalize_file_name`, then `pathconf`-sized `realpath`, then Windows-specific path APIs. If canonicalization fails, it often returns `strdup(filename)` instead of `NULL`.
- Dependencies/integration: depends on host feature macros and, on Windows, `GetFullPathName`, `GetFinalPathNameByHandle`, and `CreateFile`.
- Risks/study notes: semantics are intentionally forgiving rather than strict; failure to resolve may still yield a copied noncanonical input. Windows handling strips `//?/` prefixes and normalizes slashes, which is ABI-path-sensitive for tools comparing names.

## `sources/binutils-gdb/libiberty/make-relative-prefix.c`
- Purpose: computes a relocatable prefix by expressing `prefix` relative to `bin_prefix` and rebasing it onto the discovered program location.
- Important symbols/configuration: main worker `make_relative_prefix_1` with `resolve_links` toggle; public APIs are `make_relative_prefix` and `make_relative_prefix_ignore_links`. Helpers `split_directories`, `save_string`, and `free_split_directories` operate on path components.
- Dependencies/integration: integrates `lbasename`, `lrealpath`, `access`, `PATH` searching, and platform separator rules including executable suffixes on DOS/Windows-like hosts.
- Risks/study notes: behavior depends on path-component comparison, not filesystem identity. Path search can allocate on stack via `alloca` or heap depending on size. Relative prefix generation fails if there is no common directory prefix between `bin_prefix` and `prefix`.

## `sources/binutils-gdb/libiberty/make-temp-file.c`
- Purpose: chooses a temp directory and creates unique temporary filenames/files.
- Important symbols/configuration: `choose_tmpdir` memoizes a writable temp directory; `make_temp_file_with_prefix` builds `prefix + "XXXXXX" + suffix` and creates it via `mkstemps`; `make_temp_file` is a thin wrapper.
- Dependencies/integration: relies on `access`, optional `stat`, Windows `GetTempPath`, and libiberty allocators. This is the higher-level consumer of `mkstemps.c`.
- Risks/study notes: on creation failure it prints to `stderr` and aborts, so this is not a soft-failure API. Temp-dir choice is process-global and sticky after first resolution.

## `sources/binutils-gdb/libiberty/md5.c`
- Purpose: complete MD5 implementation for hashing streams or memory buffers.
- Important symbols/configuration: context lifecycle via `md5_init_ctx`, `md5_process_bytes`, `md5_process_block`, `md5_finish_ctx`, `md5_read_ctx`; convenience wrappers `md5_stream` and `md5_buffer`. Endianness is handled with `SWAP`; core rounds are encoded by `FF/FG/FH/FI`, `OP`, and `CYCLIC`.
- Dependencies/integration: depends on `md5.h` type definitions and optional libc endian headers. This is binary/tooling-relevant for checksum generation.
- Risks/study notes: MD5 is cryptographically broken for security use, though still fine for legacy integrity identifiers. Alignment handling in `md5_process_bytes` is careful and worth studying for portability patterns.

## `sources/binutils-gdb/libiberty/memchr.c`
- Purpose: fallback `memchr`.
- Important symbols/configuration: linear scan over `unsigned char` bytes for `length` bytes.
- Dependencies/integration: none beyond standard types.
- Risks/study notes: straightforward bytewise implementation; no vectorization or word-at-a-time optimization.

## `sources/binutils-gdb/libiberty/memcmp.c`
- Purpose: fallback `memcmp`.
- Important symbols/configuration: compares as `unsigned char`, returning `-1`, `0`, or `1`.
- Dependencies/integration: none beyond standard types.
- Risks/study notes: semantic match is coarse in magnitude but correct in sign; callers must not depend on exact byte-difference values.

## `sources/binutils-gdb/libiberty/memcpy.c`
- Purpose: fallback `memcpy` implemented via `bcopy`.
- Important symbols/configuration: returns destination after `bcopy(in, out, length)`.
- Dependencies/integration: assumes system `bcopy` exists and is compatible.
- Risks/study notes: `bcopy` traditionally tolerates overlap, so this may be more permissive than strict `memcpy`; portability depends on legacy libc presence.

## `sources/binutils-gdb/libiberty/memmem.c`
- Purpose: fallback substring search over raw memory.
- Important symbols/configuration: handles empty needle specially, bounds checks `haystack_len < needle_len`, then does naive first-byte check plus `memcmp`.
- Dependencies/integration: depends on `memcmp`/`string.h`; guarded for non-libc builds.
- Risks/study notes: algorithm is O(n*m) and not optimized for large inputs. It returns `haystack` for empty needle, matching GNU semantics.

## `sources/binutils-gdb/libiberty/memmove.c`
- Purpose: fallback `memmove` implemented via `bcopy`.
- Important symbols/configuration: direct wrapper `bcopy(s2, s1, n)`.
- Dependencies/integration: relies on `bcopy` overlap-safe semantics.
- Risks/study notes: correctness inherits the host `bcopy` implementation.

## `sources/binutils-gdb/libiberty/mempcpy.c`
- Purpose: GNU-style `mempcpy` fallback.
- Important symbols/configuration: returns `(char *) memcpy(dst, src, len) + len`.
- Dependencies/integration: thin wrapper over `memcpy`; useful for builder-style buffer assembly.
- Risks/study notes: if fallback `memcpy` is used, semantics follow that implementation.

## `sources/binutils-gdb/libiberty/memrchr.c`
- Purpose: reverse `memchr` fallback.
- Important symbols/configuration: scans backward from `src + length` until match or start.
- Dependencies/integration: none beyond standard types.
- Risks/study notes: correct zero-length fast path is present. Uses pointer equality with original start to terminate.

## `sources/binutils-gdb/libiberty/memset.c`
- Purpose: fallback `memset`.
- Important symbols/configuration: bytewise fill using `unsigned char *`.
- Dependencies/integration: no external dependencies.
- Risks/study notes: simple and portable, but unoptimized.

## `sources/binutils-gdb/libiberty/mkstemps.c`
- Purpose: libc replacement for `mkstemps`, creating a unique temp file from a template with suffix preservation.
- Important symbols/configuration: requires six `X` characters before the suffix; uses static `letters[]`, static evolving `value`, `TMP_MAX` retry loop, `gettimeofday`/`getpid` for entropy, and `open(..., O_CREAT|O_EXCL, 0600)`.
- Dependencies/integration: used by `make-temp-file.c`; depends on `open`, `errno`, and optional `gettimeofday`.
- Risks/study notes: entropy is modest and designed for collision avoidance, not secrecy. On exhaustion it zeroes `pattern[0]` and returns `-1`, which callers must tolerate.

## `sources/binutils-gdb/libiberty/msdos.c`
- Purpose: very small DOS/go32 compatibility stubs for missing Unix process/signal APIs.
- Important symbols/configuration: `vfork` writes an error message, `sigsetmask` is a no-op, `waitpid` returns `-1`.
- Dependencies/integration: extremely platform-specific fallback code.
- Risks/study notes: these are not semantic equivalents; they are placeholders that likely keep builds linking while making unsupported behavior fail obviously.

## `sources/binutils-gdb/libiberty/objalloc.c`
- Purpose: arena/object allocator optimized for many small allocations with optional rollback to an earlier block.
- Important symbols/configuration: `objalloc_create`, `_objalloc_alloc`, `objalloc_free`, `objalloc_free_block`; chunks use `struct objalloc_chunk`, `CHUNK_HEADER_SIZE`, `CHUNK_SIZE`, and `BIG_REQUEST`. Small allocations come from fixed-size chunks; large ones get dedicated malloc chunks that remember the previous `current_ptr`.
- Dependencies/integration: depends on `objalloc.h` for public structs/macros such as `OBJALLOC_ALIGN` and likely inline/public `objalloc_alloc` wrapper. Used where bulk-free or stack-like allocation patterns matter.
- Risks/study notes: `objalloc_free_block` assumes the pointer came from this allocator and aborts otherwise. Rollback semantics are subtle because freeing one block may free all newer chunks; understanding the difference between small-object chunks and big dedicated chunks is essential.
