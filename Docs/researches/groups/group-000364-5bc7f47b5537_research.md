## `sources/binutils-gdb/gdb/syscalls/sparc-linux.xml.in`
- Purpose: generated 32-bit SPARC Linux syscall table for GDB, containing only `<syscall name="..." number="..."/>` entries under `<syscalls_info>`.
- Important content: sourced from `arch/sparc/kernel/syscalls/syscall.tbl`; includes many 32-bit compat names (`*32` forms), newer `*_time64` syscalls, and preserves kernel numbering gaps by omission rather than placeholders.
- Dependencies/integration/risks/study notes: depends on `gdb-syscalls.dtd` and Linux kernel syscall-table format; no `groups` metadata is present here, so any categorization must happen in a later step; manual edits would drift from the kernel source quickly.

## `sources/binutils-gdb/gdb/syscalls/sparc64-linux.xml`
- Purpose: concrete SPARC64 Linux syscall description used by GDB, enriched with `groups="..."` classifications for many calls.
- Important content: same syscall-number space as the SPARC64 kernel table, but adds categories like `descriptor`, `file`, `network`, `memory`, `process`, `signal`, and `ipc`; notable 64-bit-specific entries include `memory_ordering`, `utrap_install`, and `semtimedop`.
- Dependencies/integration/risks/study notes: depends on `gdb-syscalls.dtd` and a generation pipeline that combines numbers with default grouping data; some syscalls remain ungrouped, so consumers cannot assume `groups` is always present.

## `sources/binutils-gdb/gdb/syscalls/sparc64-linux.xml.in`
- Purpose: generated raw SPARC64 Linux syscall-number table, analogous to the 32-bit `.xml.in` but for the `common 64` ABI.
- Important content: sourced from `arch/sparc/kernel/syscalls/syscall.tbl`; omits 32-bit compat syscall names, includes 64-bit-only names like `memory_ordering`, `utrap_install`, and modern calls through `removexattrat`.
- Dependencies/integration/risks/study notes: depends on `gdb-syscalls.dtd` and kernel-table stability; unlike `sparc64-linux.xml`, this file has no `groups` attributes, so it is the numeric baseline rather than the richer final metadata form.

## `sources/binutils-gdb/gdb/syscalls/update-freebsd.sh`
- Purpose: regenerates `freebsd.xml` from FreeBSD’s generated `sys/sys/syscall.h`.
- Important symbols/configuration: validates a single path argument, writes `freebsd.xml.tmp`, uses `awk` rules for normal `#define SYS_*`, obsolete-comment forms, and versioned `freebsdN_*` aliases, then finishes with `../../move-if-change`.
- Dependencies/integration/risks/study notes: depends on `sh`, `awk`, `date`, the exact FreeBSD header/comment format, and `move-if-change`; parser logic is format-sensitive and may silently miss entries if the upstream comment wording changes.

## `sources/binutils-gdb/gdb/syscalls/update-linux-defaults.sh`
- Purpose: generates `linux-defaults.xml.in`, which appears to be a syscall-to-group metadata table derived from `strace` sources rather than kernel headers.
- Important symbols/configuration: scans `$d/src/linux/` for `T*` classification flags plus `SEN(...)`, normalizes them through `grep`/`sed`/`awk`, maps flags like `TD/TF/TI/TM/TN/TP/TS` to `descriptor/file/ipc/memory/network/process/signal`, and emits `<syscall name=... groups="..."/>`.
- Dependencies/integration/risks/study notes: tightly coupled to `strace` source layout and macro conventions; output has no syscall numbers, only default groups, so it is metadata to merge with per-arch tables rather than a standalone number source.

## `sources/binutils-gdb/gdb/syscalls/update-linux-from-src.sh`
- Purpose: main Linux syscall XML regeneration driver for all `*.xml.in` files in the directory.
- Important symbols/configuration: `parse_args` validates the kernel tree; `gen_from_kernel_headers` handles arches without `syscall.tbl` via `headers_install` plus `update-linux.sh`; `one` parses syscall tables, filters selected ABIs, adds ARM private syscalls, skips `reserved*`/`unused*`, and renames conflicting removed entries to `old...`; `regen` maps filenames to kernel table paths, ABI selectors, offsets, and start years.
- Dependencies/integration/risks/study notes: Bash-specific (`local`, arrays, `shopt -s extglob`, process substitution) and GNU-tooling-heavy (`sort -V`, `gensub` in `awk`); strongly tied to Linux tree layout and hardcoded arch knowledge, so new table formats or new arch rules require script updates.

## `sources/binutils-gdb/gdb/syscalls/update-linux.sh`
- Purpose: fallback Linux generator for arches where syscall numbers come from installed kernel headers instead of a `syscall.tbl`.
- Important symbols/configuration: takes an output file plus optional compiler flags, sets a special copyright start year for `aarch64` and `riscv`, preprocesses `#include <asm/unistd.h>` with `gcc -E -dD`, extracts `__NR_` and `__NR3264_` macros, and emits `<syscall name="..." number="..."/>`.
- Dependencies/integration/risks/study notes: depends on `gcc` and correct include-path arguments from the caller; macro-alias handling is minimal and header-style-sensitive, so unexpected macro indirection or header changes can introduce duplicates or omissions.

## `sources/binutils-gdb/gdb/syscalls/update-netbsd.sh`
- Purpose: regenerates `netbsd.xml` from NetBSD’s generated `sys/sys/syscall.h`.
- Important symbols/configuration: like the FreeBSD script, but with extra `awk` skip rules for `_SYS_SYSCALL_H_`, `MAXSYSARGS`, `NSYSENT`, and similar header noise; emits aliases for versioned `netbsdN_*` names and writes through `move-if-change`.
- Dependencies/integration/risks/study notes: depends on NetBSD header formatting and exact comment text for obsolete/versioned syscalls; this is a lightweight parser, not a robust grammar, so upstream formatting drift is the main failure mode.

## `sources/binutils-gdb/gdb/system-gdbinit/elinos.py`
- Purpose: Python system-gdbinit helper that configures shared-library lookup for ELinOS environments.
- Important symbols/configuration: `get_elinos_environment()` reads `ELINOS_PROJECT`, `ELINOS_CDK`, and `ELINOS_TARGET`, plus globbed `xenomai-[0-9.]*` directories; `elinos_init()` sets `solib-absolute-prefix` and a colon-joined `solib-search-path`.
- Dependencies/integration/risks/study notes: depends on the `gdb` Python module, environment variables, and directory naming conventions; warnings are non-fatal, so misconfiguration degrades behavior silently rather than stopping execution.

## `sources/binutils-gdb/gdb/system-gdbinit/wrs-linux.py`
- Purpose: minimal Python gdbinit helper for WRS/Linux environments.
- Important symbols/configuration: checks `ENV_PREFIX` and runs `gdb.execute("set sysroot ...")`; otherwise prints warnings about likely library lookup failures.
- Dependencies/integration/risks/study notes: depends on the `gdb` Python API and a correctly populated `ENV_PREFIX`; there is no path validation and no extra solib-path setup beyond `sysroot`.

## `sources/binutils-gdb/gdb/target-connection.c`
- Purpose: maintains GDB’s global list of active target connections and implements `info connections`.
- Important symbols/configuration: static `std::map<int, process_stratum_target *> process_targets`, monotonic `highest_target_connection_num`, `connection_list_add/remove`, `make_target_connection_string`, `print_connection`, and `info_connections_command`; removal notifies `gdb::observers::connection_removed` before clearing the target’s `connection_number`.
- Dependencies/integration/risks/study notes: integrates with `process_stratum_target`, `inferior`, `ui_out`, observer infrastructure, and command registration; raw pointers in a global map mean lifetime discipline matters, and numbering is never reused.

## `sources/binutils-gdb/gdb/target-connection.h`
- Purpose: public header for the target-connection registry helpers.
- Important symbols/configuration: forward declaration of `process_stratum_target`, plus declarations for `connection_list_add`, `connection_list_remove`, and `make_target_connection_string`.
- Dependencies/integration/risks/study notes: very small interface surface; callers are responsible for pairing add/remove correctly so the global registry in `target-connection.c` stays coherent.

## `sources/binutils-gdb/gdb/target-dcache.c`
- Purpose: per-address-space target memory cache management, plus user-visible toggles for stack/code caching.
- Important symbols/configuration: `target_dcache_aspace_key` stores a `DCACHE` in the `address_space` registry; `target_dcache_init_p/get/get_or_init/invalidate` expose cache lifecycle; `stack_cache_enabled_1`/`stack_cache_enabled` and `code_cache_enabled_1`/`code_cache_enabled` split UI state from effective state to avoid redundant flushes; `maint flush dcache` invalidates the current program space cache.
- Dependencies/integration/risks/study notes: depends on `dcache.h`, `progspace.h`, CLI command APIs, and `current_program_space`; invalidation commands only touch the current address space, so stale cache state in other spaces is possible until they are explicitly flushed or recreated.

## `sources/binutils-gdb/gdb/target-dcache.h`
- Purpose: exported API for target dcache access and policy checks.
- Important symbols/configuration: declares invalidate/get/get_or_init/init-predicate helpers plus `stack_cache_enabled_p()` and `code_cache_enabled_p()`.
- Dependencies/integration/risks/study notes: consumers see `DCACHE *` but not the storage mechanism; this header is the stable access point while `target-dcache.c` owns command wiring and cache-state transitions.

## `sources/binutils-gdb/gdb/target-debug.h`
- Purpose: helper printer library for autogenerated debug-target wrappers.
- Important symbols/configuration: dozens of `target_debug_print_*` functions stringify arguments/results for `target_ops` methods, covering scalars, pointers, arrays, vectors, signals, `target_waitstatus`, `x86_xsave_layout`, and displaced-step status enums; comments note this header is consumed by generated code from `make-target-delegates`.
- Dependencies/integration/risks/study notes: tightly coupled to current target-layer types and method signatures; many printers intentionally reduce objects to addresses or numeric enums, which keeps debug logs cheap but low-fidelity, and some printers assume non-null inputs.

## `sources/binutils-gdb/gdb/target-delegates-gen.c`
- Purpose: generated boilerplate implementing delegation for `target_ops`, default behavior for `dummy_target`, and tracing wrappers for `debug_target`.
- Important symbols/configuration: each visible method follows a three-layer pattern: `target_ops::method()` forwards to `beneath()`, `dummy_target::method()` returns a default/sentinel or calls helpers like `default_*`, `noprocess`, or `tcomplain`, and `debug_target::method()` logs entry/exit with `target_debug_printf_nofunc` and printers from `target-debug.h`.
- Dependencies/integration/risks/study notes: generated by `make-target-delegates.py`, so edits should be made in the generator or source interface rather than here; behavior changes when `target_ops` gains/removes methods, and debug logging quality/safety inherits the limitations of the printer helpers.
