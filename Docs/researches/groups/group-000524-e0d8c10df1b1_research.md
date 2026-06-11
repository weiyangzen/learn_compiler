## `sources/binutils-gdb/libiberty/obstack.c`
- Purpose: runtime backing for `obstack.h` macros, implementing chunked object-stack allocation, chunk growth, rollback free, debug membership checks, memory accounting, and the default allocation-failure handler.
- Important symbols/configuration: `_obstack_begin`, `_obstack_begin_1`, `_obstack_newchunk`, `_obstack_free`, `_obstack_allocated_p`, `_obstack_memory_used`, `obstack_alloc_failed_handler`. Build-time behavior is heavily gated by `_LIBC`, `_OBSTACK_INTERFACE_VERSION`, `_GNU_OBSTACK_INTERFACE_VERSION`, `_OBSTACK_ELIDE_CODE`, `_OBSTACK_NO_ERROR_HANDLER`, and compiler/alignment feature macros.
- Dependencies: `obstack.h`/`config.h`, allocator callbacks stored in `struct obstack`, `__PTR_ALIGN`, `memcpy`, `abort`, `exit`, optional gettext/libintl, and glibc-only `__fxprintf`.
- Integration role: shared low-level storage primitive used across GNU codebases; callers normally use macros in `obstack.h`, while this file supplies the out-of-line helpers and ABI-sensitive implementation.
- Risks: ABI compatibility is explicitly called out; changing function signatures or struct assumptions requires interface-version coordination. `_obstack_newchunk` does overflow-aware sizing, but chunk sizing and alignment rules are subtle. Failure handler is expected not to return. `_obstack_free` aborts on foreign pointers.
- Study notes: note the dual callback ABI (`plain` vs `extra_arg`), the optimization that frees the old chunk when it contained only the moved object, and the libc-elision block that avoids duplicate code when host glibc already provides a compatible obstack.

## `sources/binutils-gdb/libiberty/partition.c`
- Purpose: implements a partition/disjoint-set structure over consecutive integers using circular linked lists rather than parent/rank trees.
- Important symbols/configuration: `partition_new`, `partition_delete`, `partition_union`, `partition_print`, and private comparator `elem_compare`. Each `partition_elem` tracks `class_element`, `next`, and `class_count`.
- Dependencies: `libiberty.h` for `xmalloc`, `partition.h` for exposed types, standard `free`, `memset`, `qsort`, and `fprintf`.
- Integration role: utility data structure for grouping integers into equivalence classes, with deterministic printing for debugging or diagnostics.
- Risks: no bounds checking on `elem1`/`elem2`; misuse can corrupt memory. This is not a classic union-find with path compression, so large workloads depend on class-list traversal and may have higher union cost. `partition_print` allocates `O(n)` scratch buffers each call.
- Study notes: union-by-size is implemented by swapping operands so only the smaller class list is scanned to rewrite `class_element`. Canonical element is the existing `class_element` from the larger class, not necessarily the minimum member.

## `sources/binutils-gdb/libiberty/pex-common.c`
- Purpose: platform-independent core for process execution pipelines: object setup, temp-file/pipeline plumbing, status collection, output/error stream access, and cleanup.
- Important symbols/configuration: `pex_init_common`, `pex_run_in_environment`, `pex_run`, `pex_input_file`, `pex_input_pipe`, `pex_read_output`, `pex_read_err`, `pex_get_status`, `pex_get_times`, `pex_free`; internal helpers `pex_add_remove`, `temp_file`, `pex_get_status_and_time`. Behavior depends on flags such as `PEX_LAST`, `PEX_USE_PIPES`, `PEX_SUFFIX`, `PEX_STDERR_TO_PIPE`, `PEX_SAVE_TEMPS`, `PEX_RECORD_TIMES`, and binary/append flags.
- Dependencies: `libiberty.h` allocation/temp helpers (`XNEW`, `XRESIZEVEC`, `xstrdup`, `concat`, `make_temp_file`), `pex-common.h` abstractions, and per-platform `pex_funcs` methods for open/pipe/spawn/wait/close.
- Integration role: central state machine behind all `pex_*` front-ends; platform files only implement `struct pex_funcs`.
- Risks: sequencing constraints are strict. Mixing temp-file and pipe modes incorrectly yields `EINVAL`-style failures. Cleanup paths must avoid descriptor leaks and double-closes. `pex_free` waits on forgotten children, which is useful but can block unexpectedly.
- Study notes: temp-file pipelines force synchronization before downstream stages open the file. Ownership of generated temp names is carefully tracked via `next_input_name_allocated` and `remove[]`.

## `sources/binutils-gdb/libiberty/pex-common.h`
- Purpose: shared interface contract for the portable execution subsystem.
- Important symbols/configuration: `struct pex_obj`, `struct pex_funcs`, file-descriptor constants (`STDIN_FILE_NO`, `STDOUT_FILE_NO`, `STDERR_FILE_NO`), pipe indices (`READ_PORT`, `WRITE_PORT`), and `install_error_msg`.
- Dependencies: `config.h`, `libiberty.h`, `stdio.h`, and optionally `sys/types.h` for `pid_t`.
- Integration role: this header defines the object layout consumed by `pex-common.c` and every platform backend (`pex-unix.c`, `pex-win32.c`, etc.), so it is the structural ABI for libiberty’s process launcher internals.
- Risks: `struct pex_obj` fields are manipulated directly by backend code, so layout changes are cross-file sensitive. Backend callbacks must honor ownership and close semantics exactly as documented or the common layer will leak FDs or mis-handle child lifecycle.
- Study notes: `exec_child` is the most demanding callback: it must implement descriptor installation, optional `PEX_STDERR_TO_STDOUT`, error reporting, and child creation in one platform-specific hook.

## `sources/binutils-gdb/libiberty/pex-djgpp.c`
- Purpose: DJGPP backend for the `pex` API, using synchronous `spawn*` execution and temp files because DJGPP lacks pipe support here.
- Important symbols/configuration: backend callback table `funcs`, exported `pex_init`, and static callbacks `pex_djgpp_open_read`, `pex_djgpp_open_write`, `pex_djgpp_exec_child`, `pex_djgpp_close`, `pex_djgpp_wait`. `PEX_USE_PIPES` is forcibly cleared.
- Dependencies: `pex-common.h`, DOS/Unix-ish I/O APIs (`open`, `close`, `dup`, `dup2`), `spawnv/spawnvp/spawnve/spawnvpe`, and `XRESIZEVEC`.
- Integration role: plugs into `pex_init_common`; execution is logically asynchronous to the common layer but physically already completed, so `wait` just replays cached statuses from `obj->sysdep`.
- Risks: redirection mutates the parent standard descriptors around `spawn*`; error paths before restoration can leave the process in a bad stdio state. No pipe support means callers relying on streaming semantics degrade to temp-file mode only.
- Study notes: returned `pid_t` is synthetic (`obj->count` index), not an OS PID. `pex_djgpp_wait` zeroes timing data because this backend does not collect per-process resource usage.

## `sources/binutils-gdb/libiberty/pex-msdos.c`
- Purpose: intended generic MSDOS backend for `pex`, implemented via temporary files and `system()` rather than real process handles or pipes.
- Important symbols/configuration: `struct pex_msdos`, `PEX_MSDOS_FILE_COUNT`, `PEX_MSDOS_FD_OFFSET`, callback table `funcs`, `pex_init`, `pex_msdos_open`, `pex_msdos_exec_child`, `pex_msdos_wait`, `pex_msdos_cleanup`. Pipe support is disabled.
- Dependencies: `pex-common.h`, `safe-ctype.h`, `process.h`, `system`, `fopen`, `remove`, `concat`, `choose_temp_base`, `XNEW/XRESIZEVEC`.
- Integration role: emulates file-descriptor passing by assigning synthetic FD numbers mapped to filenames in `obj->sysdep`, then builds a shell command plus response file for execution.
- Risks: the visible code has multiple apparent defects: duplicate prototype declaration, `pex_init_common(..., funcs)` missing `&`, writes to `ret->files`/`ret->statuses` instead of `((struct pex_msdos*)ret->sysdep)->...`, `fdinex`/`fdindex` mismatch, misspelled `pe_msdos_fdindex`, missing return in `pex_msdos_close`, `temp_base`/`tempbase` inconsistency, `program` vs `executable`, `PEXEXECUTE_SEARCH` naming mismatch, wrong parameter order/signature around `errdes`/`toclose`, and `msdos` vs `ms` in cleanup. As shown, this snippet is not compile-clean.
- Study notes: conceptually it mirrors the DJGPP design of caching statuses in `sysdep`, but the visible implementation looks bit-rotted and is the clearest hotspot for source-level triage.

## `sources/binutils-gdb/libiberty/pex-one.c`
- Purpose: tiny convenience wrapper to execute a single program, wait for it, and free the `pex` object.
- Important symbols/configuration: `pex_one`; it uses `pex_init`, `pex_run`, `pex_get_status`, and `pex_free`.
- Dependencies: `config.h`, `libiberty.h`, and whichever platform-specific `pex_init` is linked.
- Integration role: simple front door for callers that do not need multi-stage pipelines or manual status collection.
- Risks: `pex_init` is called with `0` rather than forwarding `flags`, so only `pex_run` receives execution flags; that is fine for run-time flags like `PEX_SEARCH`/`PEX_LAST`, but anything intended to affect object initialization would not propagate. On `pex_get_status` failure it sets `*err = 0`, losing root-cause errno.
- Study notes: this wrapper always allocates and tears down a full `pex_obj`, so it favors API simplicity over minimal overhead.

## `sources/binutils-gdb/libiberty/pex-unix.c`
- Purpose: Unix/UWIN/VMS backend for `pex`, with several child-launch strategies (`spawnve`, `posix_spawn`, or `vfork`+`exec`) plus wait/time accounting and pipe support.
- Important symbols/configuration: exported `pex_init`; callback table `funcs`; `pex_wait`; backend callbacks for open/write/close/wait/pipe/fdopen/cleanup; helper routines `save_and_install_fd` and `restore_fd`. Major compile-time branches: `HAVE_WAIT4`, `HAVE_WAITPID`, `HAVE_GETRUSAGE`, `HAVE_SPAWNVE/HAVE_SPAWNVPE`, `HAVE_POSIX_SPAWN/HAVE_POSIX_SPAWNP`, `O_CLOEXEC`, `VMS`.
- Dependencies: `pex-common.h`, `libiberty.h`, global `environ`, POSIX fd/process APIs, optional `posix_spawn*`, optional VMS pointer-width helpers, and `xstrerror`.
- Integration role: primary full-featured backend for POSIX-like systems, including real pipes, resource timing, and script-safe exec fallback behavior in the vfork path.
- Risks: descriptor choreography is subtle and platform-branch-specific. The `vfork` path mutates global `environ` in the child and depends on disciplined restoration in the parent. Cleanup with `done` sends `SIGTERM` before waiting, which may surprise callers relying on passive reap semantics during `pex_free`.
- Study notes: the file is effectively three launchers sharing one contract. The `vfork` implementation includes an error-report pipe to preserve child-side `exec` failure details without using unsafe stdio. The no-`waitpid` fallback stores unmatched statuses in a linked list hung off `obj->sysdep`.

## `sources/binutils-gdb/libiberty/pex-win32.c`
- Purpose: Win32 backend for `pex`, covering file/pipe setup, CreateProcess-based spawning, Windows command-line quoting, executable lookup, optional script fallback, and process waiting.
- Important symbols/configuration: `backslashify`, `argv_to_cmdline`, `find_executable`, `win32_spawn`, `spawn_script`, backend callbacks, and `pex_init`. Optional `USE_MINGW_MSYS` adds registry/INI-based interpreter root discovery for MSYS/MinGW environments.
- Dependencies: `pex-common.h`, Win32 APIs (`CreateProcess`, `CreateFile`, `WaitForSingleObject`, registry APIs, `SetHandleInformation`), CRT fd wrappers (`_open`, `_dup`, `_pipe`, `_get_osfhandle`), `writeargv`, `make_temp_file`, and allocation helpers.
- Integration role: Windows-specialized execution engine preserving the same `pex` common-layer semantics, including pipe support and temp cleanup registration.
- Risks: Windows quoting and interpreter detection are historically brittle; this file contains a lot of policy for `.exe/.bat/.cmd/.com` probing and `#!` emulation. Long command lines trigger a response-file fallback, which changes child argv delivery semantics. `pex_win32_exec_child` duplicates descriptors and depends on correct inheritance handling to avoid deadlocks or invalid-handle failures.
- Study notes: environment blocks must be sorted case-insensitively by variable name, which is why `env_compare` exists. `spawn_script` is only a fallback after direct executable launch fails, approximating Unix shebang handling on Windows.

## `sources/binutils-gdb/libiberty/pexecute.c`
- Purpose: compatibility layer that reimplements legacy `pexecute`/`pwait` on top of newer `pex_*` APIs.
- Important symbols/configuration: static globals `pex` and `idx`, plus public `pexecute` and `pwait`. Legacy flags are translated to `PEX_USE_PIPES`, `PEX_LAST`, and `PEX_SEARCH`.
- Dependencies: `config.h`, `libiberty.h`, `pex_init`, `pex_run`, `pex_get_status`, `pex_free`, `XNEWVEC`, and `free`.
- Integration role: preserves older libiberty process-launch API for callers not yet migrated to `pex_*`.
- Risks: global singleton state means only one execution chain can be active at a time, making this non-reentrant and thread-hostile. The implementation now requires status retrieval in order for automatic teardown semantics to line up cleanly.
- Study notes: the returned “pid” is not a real PID; it is a one-based index into the status array. Error reporting is string-format oriented (`errmsg_fmt`, `errmsg_arg`) because that matches the older API contract.

## `sources/binutils-gdb/libiberty/physmem.c`
- Purpose: portable physical-memory probing helpers returning total and available RAM as `double`.
- Important symbols/configuration: `physmem_total`, `physmem_available`; many OS feature probes such as `_SC_PHYS_PAGES`, `HAVE_PSTAT_GETSTATIC`, `HAVE_SYSMP`, `HAVE_GETSYSINFO`, `HAVE_SYSCTL`, `_WIN32`, and `HAVE__SYSTEM_CONFIGURATION`. Optional `DEBUG` builds a local `main`.
- Dependencies: wide set of OS headers and APIs (`sysconf`, `pstat_getstatic`, `sysmp`, `getsysinfo`, `sysctl`, AIX `_system_configuration`, Windows `GlobalMemoryStatusEx`/`GlobalMemoryStatus`), plus `ARRAY_SIZE` from `libiberty.h`.
- Integration role: utility routine for heuristics elsewhere in GNU tooling that need an approximate memory budget without linking platform-specific code directly.
- Risks: `double` loses integer precision for very large memory sizes, though still adequate for coarse heuristics. Some fallbacks are approximate or obsolete, especially Windows `GlobalMemoryStatus` and final `total/4` guess for available memory.
- Study notes: this file is mostly compile-time platform selection rather than runtime abstraction. Returning `0` for unknown total and `total/4` for unknown available memory encodes “best effort” rather than strict accuracy.

## `sources/binutils-gdb/libiberty/putenv.c`
- Purpose: fallback `putenv` implementation layered on top of `setenv`/`unsetenv`.
- Important symbols/configuration: local macro remapping `#define putenv libiberty_putenv` to avoid symbol clashes during inclusion, then public `putenv` implementation. Uses `alloca` portability handling and `HAVE_*` feature macros.
- Dependencies: `config.h`, `ansidecl.h`, `stdlib.h`, `string.h`, `setenv`, `unsetenv`, and optional `alloca.h`.
- Integration role: compatibility shim for systems lacking a suitable native `putenv` or when libiberty wants consistent semantics.
- Risks: semantics differ from classic `putenv`, which historically may retain the caller-provided storage directly; this implementation copies the name and delegates to `setenv`, so pointer-alias expectations do not apply. It also treats strings without `=` as deletes.
- Study notes: implementation is intentionally tiny because it piggybacks on existing environment APIs; stack allocation is only for the temporary variable-name slice.

## `sources/binutils-gdb/libiberty/random.c`
- Purpose: standalone BSD-derived `random`/`srandom`/`initstate`/`setstate` implementation with selectable generator quality based on state size.
- Important symbols/configuration: generator types `TYPE_0..TYPE_4`, thresholds `BREAK_0..BREAK_4`, polynomial metadata arrays `degrees[]`/`seps[]`, default state table `randtbl`, global generator state (`state`, `fptr`, `rptr`, `rand_type`, `rand_deg`, `rand_sep`, `end_ptr`), and public functions `random`, `srandom`, `initstate`, `setstate`.
- Dependencies: only `errno`; the file carries its own `LONG_MAX`, `ULONG_MAX`, and `NULL` fallback definitions when not using the disabled standard-header branch.
- Integration role: libc-compat random-number facility for portability layers that cannot rely on the host C library exposing BSD `random` APIs.
- Risks: all state is global, so this is not thread-safe or reentrant. The algorithm is deterministic and not cryptographically secure. `initstate`/`setstate` rely on callers providing correctly sized and preserved buffers; corrupted state encodings lead to `EINVAL`.
- Study notes: small state (`<32` bytes) falls back to an LCG; larger state uses additive feedback with trinomials. The state header multiplexes generator type and rear-pointer offset into `state[-1]`, which is the key to understanding `setstate` persistence.
