## `sources/binutils-gdb/libiberty/sort.c`
- Purpose: implements `sort_pointers(size_t n, void **pointers, void **work)`, a stable radix/counting sort over raw pointer byte values, using `work` as scratch space.
- Important symbols/config: local `digit_t` is `unsigned char`; `DIGIT_MAX` drives the `count[256]` histogram; endianness is detected at runtime; `UNIT_TEST` builds a standalone random-pointer sorter using `XNEWVEC`.
- Dependencies/integration/risks/study notes: depends on `libiberty.h`, `sort.h`, `memset`, `abort`; intended as a linear-time primitive for pointer-key ordering in libiberty. The big-endian offset calculation (`j = sizeof(void*)/sizeof(digit_t) - i`) looks off by one for byte indexing, which is worth auditing. It also aborts on odd pointer-byte counts and sorts by pointer representation, not object contents or portable address semantics.

## `sources/binutils-gdb/libiberty/spaces.c`
- Purpose: `spaces(int count)` returns a pointer to a reusable static buffer containing `count` spaces plus a trailing NUL.
- Important symbols/config: static `buf` and `maxsize`; on growth it frees/reallocates and fills the new buffer once, then returns `buf + maxsize - count` so smaller requests reuse the tail.
- Dependencies/integration/risks/study notes: uses `malloc`/`free`, `ansidecl.h`, `libiberty.h`; this is a tiny formatting helper for callers that need blank padding. It is process-global, not thread-safe, and negative or first-call zero counts are not validated, so edge-case callers should be checked.

## `sources/binutils-gdb/libiberty/splay-tree.c`
- Purpose: generic splay-tree container with lookup, insert, remove, min/max, predecessor/successor, traversal, and configurable allocation/deallocation hooks.
- Important symbols/config: rotation helpers `rotate_left`/`rotate_right`; `splay_tree_splay`; nonrecursive `splay_tree_delete_helper` and `splay_tree_foreach_helper`; constructors `splay_tree_new*`; convenience comparators for ints, pointers, and strings; `splay_tree_delete_pointers`.
- Dependencies/integration/risks/study notes: depends on `libiberty.h`, `splay-tree.h`, `xmalloc` helpers, `strcmp`, `free`. Integration point is a reusable intrusive-ish associative structure with caller-supplied key/value ownership policy. Risks: delete helper temporarily repurposes `node->key` as a next pointer, traversal/init code is not synchronized, `splay_tree_compare_ints` truncates to `int`, and `remove` preserves BST order but does not rebalance beyond the initial splay.

## `sources/binutils-gdb/libiberty/stack-limit.c`
- Purpose: `stack_limit_increase(unsigned long pref)` attempts to raise `RLIMIT_STACK` to a preferred byte size.
- Important symbols/config: guarded entirely by `HAVE_SETRLIMIT`, `HAVE_GETRLIMIT`, `RLIMIT_STACK`, and `RLIM_INFINITY`; silently clamps requested size to `rlim_max`.
- Dependencies/integration/risks/study notes: uses `<sys/resource.h>` and `ansidecl.h`; this is an optional runtime portability helper for stack-hungry tools. No status is returned, failures are ignored, and unsupported platforms compile to a no-op.

## `sources/binutils-gdb/libiberty/stpcpy.c`
- Purpose: fallback `stpcpy` implementation returning `dst + strlen(src)` after copying the terminating NUL.
- Important symbols/config: computes `len = strlen(src)` and uses `memcpy(dst, src, len + 1) + len`.
- Dependencies/integration/risks/study notes: depends on `strlen` and `memcpy`; used where system `stpcpy` is missing. Like the standard function, it assumes non-overlapping buffers.

## `sources/binutils-gdb/libiberty/stpncpy.c`
- Purpose: fallback `stpncpy` implementation that copies exactly `len` bytes, zero-padding as needed, and returns the end of the copied source substring.
- Important symbols/config: measures `strlen(src)`, clamps to `len`, then returns `strncpy(dst, src, len) + n`.
- Dependencies/integration/risks/study notes: depends on `strlen` and `strncpy`; this is a compatibility shim. Behavior inherits `strncpy`’s quirks, including zero padding and no guaranteed NUL if truncation occurs.

## `sources/binutils-gdb/libiberty/strcasecmp.c`
- Purpose: bytewise case-insensitive `strcmp` replacement.
- Important symbols/config: static 256-byte `charmap[]` folds ASCII upper/lowercase pairs and some high-bit bytes; main loop compares `charmap[u1]` vs `charmap[u2]`.
- Dependencies/integration/risks/study notes: self-contained except for basic headers; intended for hosts lacking `strcasecmp`. It is locale-insensitive and byte-oriented, so it is unsuitable for Unicode or locale-aware comparisons.

## `sources/binutils-gdb/libiberty/strchr.c`
- Purpose: portable fallback `strchr`.
- Important symbols/config: simple linear scan returning the first matching character.
- Dependencies/integration/risks/study notes: tiny standalone compatibility implementation. The doc comment says `c == '\0'` is undefined, but this implementation will actually return the terminator position.

## `sources/binutils-gdb/libiberty/strdup.c`
- Purpose: fallback `strdup` implemented with `malloc` and `memcpy`.
- Important symbols/config: computes `strlen(s) + 1`, allocates, copies, returns `NULL` on allocation failure.
- Dependencies/integration/risks/study notes: compatibility helper for missing libc functionality. Ownership transfers to caller; no libiberty fail-fast behavior here.

## `sources/binutils-gdb/libiberty/strerror.c`
- Purpose: errno translation layer providing `errno_max`, optional fallback `strerror`, `strerrno`, and `strtoerrno`.
- Important symbols/config: large compile-time `error_table[]`; lazy runtime tables `error_names` and optionally `sys_errlist`; `HAVE_SYS_ERRLIST`, `HAVE_STRERROR`, and `EVMSERR` alter behavior.
- Dependencies/integration/risks/study notes: depends on `config.h`, `libiberty.h`, `errno.h`, `malloc`, `memset`, `strcmp`, `sprintf`. Integration role is portability around inconsistent host errno tables. Risks: lazy init is unsynchronized, failure paths leak partial state, `strtoerrno` is linear scan, and `strerror`/`strerrno` use static buffers for unknown codes.

## `sources/binutils-gdb/libiberty/strncasecmp.c`
- Purpose: bytewise case-insensitive `strncmp` replacement.
- Important symbols/config: same style of `charmap[]` as `strcasecmp`; compares up to `n` bytes and stops early on NUL.
- Dependencies/integration/risks/study notes: standalone compatibility code. Same locale/Unicode limitations as `strcasecmp`.

## `sources/binutils-gdb/libiberty/strncmp.c`
- Purpose: portable fallback `strncmp`.
- Important symbols/config: compares unsigned bytes, stops after `n` bytes or at first NUL/difference.
- Dependencies/integration/risks/study notes: compatibility implementation matching normal C-library semantics for byte strings.

## `sources/binutils-gdb/libiberty/strndup.c`
- Purpose: fallback `strndup` that copies at most `n` bytes and always NUL-terminates.
- Important symbols/config: uses `strnlen`, allocates `len + 1`, writes `result[len] = '\0'`, then `memcpy`s `len` bytes.
- Dependencies/integration/risks/study notes: depends on `strnlen`, `malloc`, `memcpy`; intended for hosts lacking `strndup`. Returns `NULL` on allocation failure.

## `sources/binutils-gdb/libiberty/strnlen.c`
- Purpose: portable fallback `strnlen`.
- Important symbols/config: straightforward loop up to `maxlen`, returning the first NUL index or `maxlen`.
- Dependencies/integration/risks/study notes: tiny helper that underpins `strndup`/`xstrndup` and other bounded-string code.

## `sources/binutils-gdb/libiberty/strrchr.c`
- Purpose: portable fallback `strrchr`.
- Important symbols/config: scans through the whole string, remembering the last matching position.
- Dependencies/integration/risks/study notes: compatibility implementation. As with `strchr.c`, the doc says searching for NUL is undefined, but the code will return the terminator.

## `sources/binutils-gdb/libiberty/strsignal.c`
- Purpose: signal translation layer providing `signo_max`, optional fallback `strsignal`, `strsigno`, `strtosigno`, and optional `psignal`.
- Important symbols/config: compile-time `signal_table[]`; lazy `signal_names` and possibly `sys_siglist`; `HAVE_SYS_SIGLIST`, `HAVE_STRSIGNAL`, and `HAVE_PSIGNAL` shape what is built.
- Dependencies/integration/risks/study notes: depends on `signal.h`, `libiberty.h`, stdio/string/stdlib. It plays the same portability role for signals that `strerror.c` plays for errno. Risks are similar: unsynchronized lazy init, linear reverse lookup, and static fallback buffers.

## `sources/binutils-gdb/libiberty/strstr.c`
- Purpose: simple fallback `strstr`.
- Important symbols/config: uses `strlen(sub)`, then repeatedly calls `strchr` for the first needle character and `strncmp` for full comparison.
- Dependencies/integration/risks/study notes: depends on other string fallbacks; integrates as layered compatibility code. Complexity is naive O(n*m), but adequate for a portability shim.

## `sources/binutils-gdb/libiberty/strtod.c`
- Purpose: weak fallback `strtod` built on `atof`, mainly to provide `endptr` advancement.
- Important symbols/config: manually recognizes whitespace/sign, `INF`/`INFINITY`, `NAN`/`NAN(...)`, decimal digits, optional single dot, and optional `e`/`E` exponent.
- Dependencies/integration/risks/study notes: depends on `safe-ctype.h` and `atof`; comment explicitly warns it is lightly tested. It is not a full ISO C parser: no hex floats, no locale handling, minimal validation, and the signature uses `char *str` rather than `const char *`.

## `sources/binutils-gdb/libiberty/strtol.c`
- Purpose: BSD-derived fallback `strtol`.
- Important symbols/config: handles whitespace/sign, base autodetection (`0`, `0x`), overflow via `cutoff`/`cutlim`, and `errno = ERANGE`; uses fallback `LONG_MAX/MIN`/`ULONG_MAX` macros if needed.
- Dependencies/integration/risks/study notes: depends on `safe-ctype.h`, `errno.h`, platform limit headers. Core integration role is portable integer parsing when libc is incomplete. It does not validate invalid bases the way modern libc often does, so nonstandard base inputs deserve scrutiny.

## `sources/binutils-gdb/libiberty/strtoll.c`
- Purpose: `long long` analogue of `strtol`, compiled only with `HAVE_LONG_LONG`.
- Important symbols/config: local typedefs `ullong_type`/`llong_type`; overflow logic mirrors `strtol`; fallback `ULLONG_MAX`/`LLONG_MAX/MIN`.
- Dependencies/integration/risks/study notes: same parser structure and same caveats as `strtol`, just widened. Availability is build-config dependent.

## `sources/binutils-gdb/libiberty/strtoul.c`
- Purpose: BSD-derived fallback `strtoul`.
- Important symbols/config: same base autodetection as `strtol`; unsigned overflow returns `ULONG_MAX` and sets `ERANGE`; leading `-` is accepted and negates the unsigned result.
- Dependencies/integration/risks/study notes: depends on `safe-ctype.h`, `errno.h`, `ansidecl.h`. Behavior intentionally tracks common `strtoul` semantics, including wraparound for negative text; invalid base handling is still not explicitly guarded.

## `sources/binutils-gdb/libiberty/strtoull.c`
- Purpose: `unsigned long long` analogue of `strtoul`, gated by `HAVE_LONG_LONG`.
- Important symbols/config: local `ullong_type`; overflow saturates to `ULLONG_MAX` and sets `ERANGE`.
- Dependencies/integration/risks/study notes: same integration role and caveats as `strtoul`, with width controlled by configure-time support.

## `sources/binutils-gdb/libiberty/strverscmp.c`
- Purpose: version-aware string comparison that treats digit runs numerically instead of purely lexically.
- Important symbols/config: state machine with `S_N`, `S_I`, `S_F`, `S_Z`; lookup tables `next_state[]` and `result_type[]`; distinguishes integral vs leading-zero “fractional” numeric runs.
- Dependencies/integration/risks/study notes: depends on `libiberty.h` and `safe-ctype.h`; useful for filename/version sorting. Logic is compact but nontrivial, and it remains byte/ASCII digit oriented rather than locale aware.

## `sources/binutils-gdb/libiberty/testsuite/Makefile.in`
- Purpose: test-build orchestration for the libiberty testsuite.
- Important symbols/config: `check` is enabled via configured `@CHECK@`; builds `test-demangle`, `test-pexecute`, `test-expandargv`, `test-strtol`, `test-doubly-linked-list`, and `demangler-fuzzer` against `../libiberty.a`; `TEST_COMPILE` injects `@DEFS@`, include paths, and `LIBCFLAGS`.
- Dependencies/integration/risks/study notes: integrates tests with the parent configured build tree and `config.status`. Coverage is selective: these targets exercise demangling, process execution, argv expansion, numeric conversion, and linked-list macros, but not most string compatibility shims in this subset.

## `sources/binutils-gdb/libiberty/testsuite/demangler-fuzzer.c`
- Purpose: standalone random-input fuzz driver for `cplus_demangle`.
- Important symbols/config: random mangled symbol prefix `"_Z"`; tunables `MAXLEN`, printable range `ALPMIN..ALPMAX`, default loop bound `DEFAULT_MAXCOUNT`; CLI options `-h`, `-s`, `-m`.
- Dependencies/integration/risks/study notes: depends on `demangle.h`, `getopt`, `rand`, `time`, stdio/stdlib. It integrates as a crude stress tool rather than a correctness test. Risks: getopt string includes `t:` but there is no `'t'` handler, and demangler results are ignored/not freed, so long fuzz runs likely leak if `cplus_demangle` allocates.

## `sources/binutils-gdb/libiberty/testsuite/test-demangle.c`
- Purpose: data-driven demangler regression harness reading triples of option/input/expected-output lines from stdin.
- Important symbols/config: resizable `struct line`; `get_line`; `protect_end` can place strings against an unmapped page; supports `--format`, `--no-params`, ctor/dtor probes, and return-type formatting flags.
- Dependencies/integration/risks/study notes: depends on `libiberty.h`, `demangle.h`, `xmalloc/xrealloc`, optional `mmap`. It is the main semantic verifier for demangling tables. Risks: parse-error `continue` statements inside option parsing only continue the inner loop, so a malformed option can still fall through into execution, and `mmap` failure is checked against `NULL` rather than `MAP_FAILED`.

## `sources/binutils-gdb/libiberty/testsuite/test-doubly-linked-list.c`
- Purpose: exercises macro-generated doubly linked list operations using an `int` node type and wrapper carrying `first/last/size`.
- Important symbols/config: `LINKED_LIST_MUTATIVE_OPS_*` and `LINKED_LIST_MERGE_SORT_*` macros generate the implementation under test; `compare_nodes`, `run_test`, and `check` validate forward/backward traversal and wrapper metadata.
- Dependencies/integration/risks/study notes: depends on `doubly-linked-list.h`, stdlib/stdio/stdbool. Integration role is smoke-testing the header macro API. The test intentionally leaks allocated nodes and focuses on structural correctness, not allocator hygiene.

## `sources/binutils-gdb/libiberty/testsuite/test-expandargv.c`
- Purpose: data-driven test harness for `expandargv`, with extra direct tests for `buildargv`.
- Important symbols/config: `test_data[]` embeds file contents plus before/after argv vectors; `\b` is a sentinel converted to embedded NUL by `run_replaces`; temp files follow `FILENAME_PATTERN`.
- Dependencies/integration/risks/study notes: depends on `libiberty.h` helpers like `dupargv`, `freeargv`, `buildargv`, `expandargv`, `xstrerror`. Coverage is good for line endings, quoting, empty args, and backslash-newline handling. Tests assume writable cwd and execute in-place file I/O.

## `sources/binutils-gdb/libiberty/testsuite/test-pexecute.c`
- Purpose: self-hosting regression suite for the newer `pex_*` API and legacy `pexecute`/`pwait`.
- Important symbols/config: helper macros `TEST_PEX_INIT/RUN/GET_STATUS/READ_OUTPUT`; `do_cmd` reuses the same executable as child process to simulate exit/error/abort/echo/pipeline behavior.
- Dependencies/integration/risks/study notes: depends on `libiberty.h`, signals, wait/resource APIs, stdio/string. It validates exit status handling, pipe chaining, stderr redirection, temp-file preservation, and legacy compatibility. Execution assumes `./test-pexecute` is runnable from the current directory.

## `sources/binutils-gdb/libiberty/testsuite/test-strtol.c`
- Purpose: regression tests for `strtol`, `strtoll`, `strtoul`, and `strtoull`.
- Important symbols/config: `enum conversion_fun`; width-dependent cases keyed by `SIZEOF_LONG` and `SIZEOF_LONG_LONG`; checks both result value and `errno`.
- Dependencies/integration/risks/study notes: depends on `libiberty.h`, configured width macros, and the conversion functions under test. Coverage focuses on base-0 autodetection and overflow edges; it does not verify `endptr`, invalid bases, or non-hex/decimal edge cases.

## `sources/binutils-gdb/libiberty/timeval-utils.c`
- Purpose: small arithmetic helpers for `struct timeval`.
- Important symbols/config: `timeval_add` normalizes carry when `tv_usec >= 1000000`; `timeval_sub` normalizes borrow when `tv_usec < 0`.
- Dependencies/integration/risks/study notes: depends on configured time headers and `timeval-utils.h`; intended as shared utility code for timing logic elsewhere. It assumes conventional `tv_usec` ranges and does not handle repeated over/underflow beyond one second.

## `sources/binutils-gdb/libiberty/tmpnam.c`
- Purpose: insecure fallback `tmpnam`.
- Important symbols/config: global `tmpnam_buffer` and `tmpnam_counter`; name template is `P_tmpdir "/t<pid>.<counter>"`; loops with `fopen(...,"r")` to probe existence.
- Dependencies/integration/risks/study notes: depends on stdio and `getpid`. This is explicitly legacy compatibility code. Risks are severe and visible: TOCTOU race, predictable names, static shared buffer, and `tmpnam_counter` only increments on collision, so repeated successful calls can return the same path.

## `sources/binutils-gdb/libiberty/unlink-if-ordinary.c`
- Purpose: deletes a path only if it refers to a regular file or symlink.
- Important symbols/config: uses `lstat` plus `S_ISREG`/`S_ISLNK`; if `S_ISLNK` is unavailable it aliases `lstat` to `stat`.
- Dependencies/integration/risks/study notes: depends on `<sys/stat.h>`, `<unistd.h>`, and `libiberty.h`; this is a safety wrapper for cleanup paths. The implementation returns `1` both for “special file” and for `lstat` failure, which does not match the comment’s promised negative-on-error behavior.

## `sources/binutils-gdb/libiberty/vasprintf.c`
- Purpose: `vasprintf` implementation that allocates a right-sized buffer and formats into it.
- Important symbols/config: helper `int_vasprintf`; sizing delegated to `libiberty_vprintf_buffer_size`; FreeBSD-specific `_BSD_VA_LIST_` signature handling; optional `TEST` harness records `global_total_width`.
- Dependencies/integration/risks/study notes: depends on `vprintf-support.h`, `malloc`, `vsprintf`, and `libiberty.h`. Integration role is the base allocator-backed formatter used by `vsnprintf` and `x*asprintf` helpers. Correctness depends on the estimate being sufficiently large and on a working `vsprintf`.

## `sources/binutils-gdb/libiberty/vfork.c`
- Purpose: trivial `vfork` fallback that simply calls `fork`.
- Important symbols/config: single exported function `vfork(void)`.
- Dependencies/integration/risks/study notes: compatibility shim only. Semantics are not the same as real `vfork`, so any code depending on address-space sharing or strict parent suspension would not be faithfully modeled.

## `sources/binutils-gdb/libiberty/vfprintf.c`
- Purpose: fallback `vfprintf` wrapper around nonstandard `_doprnt`.
- Important symbols/config: undefines `vfprintf` then forwards to `_doprnt(format, ap, stream)`.
- Dependencies/integration/risks/study notes: intended for older libc environments lacking proper varargs stdio. Portability depends on `_doprnt` existing and behaving compatibly.

## `sources/binutils-gdb/libiberty/vprintf-support.c`
- Purpose: estimates the buffer size required for `vprintf`-style formatting; used by `vasprintf` and `xvasprintf`.
- Important symbols/config: `libiberty_vprintf_buffer_size`; helper `do_strtoul` preserves `errno` on Windows; parses flags, width, precision, length modifiers (`h`, `l`, `L`, `z`, `t`, Win32 `I64`) and roughly accounts for numeric/string expansions.
- Dependencies/integration/risks/study notes: depends on stdarg, stdio, string, stdlib, `libiberty.h`. This is central sizing logic for allocation-backed printf helpers. It is heuristic, not a full format parser: unsupported specifiers/modifiers or mismatched `%n` pointer typing can make maintenance subtle.

## `sources/binutils-gdb/libiberty/vprintf-support.h`
- Purpose: header declaration for `libiberty_vprintf_buffer_size`.
- Important symbols/config: one extern prototype taking `(const char *, va_list)`.
- Dependencies/integration/risks/study notes: thin interface shared by `vasprintf.c` and `xvasprintf.c`; no extra logic here.

## `sources/binutils-gdb/libiberty/vprintf.c`
- Purpose: fallback `vprintf` implemented in terms of `vfprintf(stdout, ...)`.
- Important symbols/config: undefines `vprintf` and delegates to `vfprintf`.
- Dependencies/integration/risks/study notes: relies on a working `vfprintf`, whether host-provided or libiberty-supplied.

## `sources/binutils-gdb/libiberty/vsnprintf.c`
- Purpose: fallback `vsnprintf` implemented by formatting into a temporary `vasprintf` buffer and copying/truncating into the caller buffer.
- Important symbols/config: handles `n == 0`; returns total formatted length; frees temporary buffer.
- Dependencies/integration/risks/study notes: depends on `vasprintf`, `strlen`, `memcpy`, `free`. It is simple and portable but potentially inefficient for large outputs because it always formats the full string first.

## `sources/binutils-gdb/libiberty/vsprintf.c`
- Purpose: old-style fallback `vsprintf` using `_doprnt` and a fake `FILE`.
- Important symbols/config: only compiled when `_IOSTRG` and `_IOWRT` are available; hardcodes internal `_cnt = 12000`.
- Dependencies/integration/risks/study notes: deeply libc-implementation-specific compatibility code. The fixed internal count and lack of caller-buffer sizing make this the riskiest formatting shim in the subset.

## `sources/binutils-gdb/libiberty/waitpid.c`
- Purpose: fallback `waitpid` wrapper around plain `wait`.
- Important symbols/config: loops until `wait` returns the requested `pid` or `-1`; on MinGW, `wait` is mapped to `_cwait`.
- Dependencies/integration/risks/study notes: depends on wait headers/types and ignores the `options` argument entirely. It can consume statuses from unrelated children while searching for the target PID, so it is only a rough compatibility substitute.

## `sources/binutils-gdb/libiberty/xasprintf.c`
- Purpose: fail-fast convenience wrapper around `xvasprintf`.
- Important symbols/config: variadic `xasprintf(const char *fmt, ...)` collects a `va_list`, calls `xvasprintf`, returns allocated buffer.
- Dependencies/integration/risks/study notes: integrates with the `xmalloc`/`xexit` error model: allocation failure terminates instead of returning `NULL`.

## `sources/binutils-gdb/libiberty/xatexit.c`
- Purpose: unlimited-registration alternative to `atexit`, paired with `xexit`.
- Important symbols/config: chunked stack of `struct xatexit` blocks, each with `XATEXIT_SIZE` function slots; global `_xexit_cleanup` hook is set on first registration.
- Dependencies/integration/risks/study notes: depends on `libiberty.h`, `malloc`, `config.h`. Integration role is centralized cleanup for libiberty clients that choose the `x*` termination path. It is not thread-safe and requires callers to use `xexit`, not plain `exit`.

## `sources/binutils-gdb/libiberty/xexit.c`
- Purpose: `xexit(int code)` runs registered `xatexit` cleanup then calls `exit`.
- Important symbols/config: global function pointer `_xexit_cleanup` is shared with `xatexit.c`.
- Dependencies/integration/risks/study notes: core termination primitive used by `xmalloc` failure paths and `xatexit` users. Behavior is simple but intentionally coupled to libiberty’s own registration mechanism.

## `sources/binutils-gdb/libiberty/xmalloc.c`
- Purpose: fail-fast allocation layer: `xmalloc`, `xcalloc`, `xrealloc`, plus program-name/error-reporting helpers.
- Important symbols/config: `xmalloc_set_program_name`; `xmalloc_failed`; optional `sbrk` tracking for cumulative allocation reporting; zero-size allocations are normalized to 1 byte.
- Dependencies/integration/risks/study notes: depends on `libiberty.h`, `environ.h`, stdio, and host allocation APIs. This is foundational infrastructure across libiberty. Risks: no integer-overflow checks for `nelem * elsize` or other size arithmetic, and `sbrk`-based diagnostics are platform-specific.

## `sources/binutils-gdb/libiberty/xmemdup.c`
- Purpose: fail-fast memory duplication helper using `xmalloc`.
- Important symbols/config: allocates `alloc_size`, zero-fills the tail when `alloc_size > copy_size`, then copies `copy_size` bytes from input.
- Dependencies/integration/risks/study notes: depends on `xmalloc`, `memset`, `memcpy`. Useful for struct cloning with explicit padding. It trusts the caller that `copy_size <= alloc_size`; otherwise it will overflow the destination.

## `sources/binutils-gdb/libiberty/xstrdup.c`
- Purpose: fail-fast `strdup` using `XNEWVEC`.
- Important symbols/config: allocates `strlen(s) + 1` and copies the bytes with `memcpy`.
- Dependencies/integration/risks/study notes: depends on `libiberty.h` allocation macros and string headers. This is the ownership-safe counterpart to plain `strdup`.

## `sources/binutils-gdb/libiberty/xstrerror.c`
- Purpose: wrapper around `strerror` that never returns `NULL`.
- Important symbols/config: VMS-specific variadic `strerror` handling; fallback static buffer formatted as `"undocumented error #%d"`.
- Dependencies/integration/risks/study notes: depends on `config.h`, `libiberty.h`, stdio, and host `strerror`. Integration role is robust error reporting for tests and utilities. Unknown-code fallback uses shared static storage, so it is not thread-safe.

## `sources/binutils-gdb/libiberty/xstrndup.c`
- Purpose: fail-fast bounded string duplication using `strnlen` and `XNEWVEC`.
- Important symbols/config: computes bounded length, allocates `len + 1`, writes final NUL, copies `len` bytes.
- Dependencies/integration/risks/study notes: same role as `strndup`, but aligned with libiberty’s fail-fast allocator model.

## `sources/binutils-gdb/libiberty/xvasprintf.c`
- Purpose: fail-fast `vasprintf` equivalent.
- Important symbols/config: computes `total_width` via `libiberty_vprintf_buffer_size`, allocates with `xmalloc`, formats with `vsprintf`.
- Dependencies/integration/risks/study notes: depends on `vprintf-support.h`, `xmalloc`, and `vsprintf`. Integration role is the backend for `xasprintf`. It inherits the sizing/parser limitations of `vprintf-support.c` and the safety profile of the underlying `vsprintf`.

## `sources/binutils-gdb/libsframe/Makefile.am`
- Purpose: automake input for building `libsframe` and its headers, docs, and tests.
- Important symbols/config: `AM_CPPFLAGS` includes `../include` and `../libctf`; warning flags come from `@ac_libsframe_warn_cflags@`; library versioning uses `libtool-version` and optional linker version scripts via `HAVE_LD_VERSION_SCRIPT`/`HAVE_SOLARIS_LD`; installation depends on `INSTALL_LIBBFD`.
- Dependencies/integration/risks/study notes: integrates the `sframe.c`, `sframe-dump.c`, and `sframe-error.c` sources into `libsframe.la`, with `doc/local.mk` and `testsuite/local.mk` folded in. Public headers are exported only in install-enabled builds. The file is build-configuration only; symbol-export behavior is primarily delegated to linker support.
