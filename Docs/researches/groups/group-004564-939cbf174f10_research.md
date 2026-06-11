## `sources/bpf-next/tools/perf/util/vdso.h`
Purpose: tiny perf utility header for recognizing and managing VDSO DSOs/maps.

Important symbols/configuration: `VDSO__MAP_NAME`, `DSO__NAME_VDSO*` define canonical names; `is_vdso_map()` is a strict string match against `"[vdso]"`; forward declarations expose `dso__is_vdso()`, `machine__findnew_vdso()`, and `machine__exit_vdso()`.

Dependencies: `linux/types.h`, `string.h`, `stdbool.h`, plus opaque `struct dso`, `machine`, `thread`.

Integration role: lets perf’s symbol/machine code special-case VDSO mappings without pulling larger headers into every caller.

Risks/study notes: `is_vdso_map()` only matches the exact map name, not `vdso32`/`vdsox32`; those variants are handled elsewhere via DSO naming helpers, so callers must choose the right predicate.

## `sources/bpf-next/tools/perf/util/zlib.c`
Purpose: gzip helpers for perf/tooling, mainly decompressing a gzip file into an already-open output FD and checking gzip magic bytes.

Important symbols/configuration: `CHUNK_SIZE` is fixed at 16 KiB; `gzip_decompress_to_file()` mmaps the entire input, initializes zlib with `inflateInit2(..., 16 + MAX_WBITS)` to accept gzip framing, streams output via `writen()`, and returns `0/-1`; `gzip_is_compressed()` checks the `0x1f 0x8b` header.

Dependencies: zlib, POSIX file APIs (`open`, `fstat`, `mmap`, `read`, `close`), and `util/compress.h` for the public interface plus `internal/lib.h` for `writen()`.

Integration role: shared decompression backend for perf artifacts stored as gzip.

Risks/study notes: input is fully mmapped, so very large files scale poorly in address space; errors collapse to `-1`, losing zlib-specific diagnostics; `gzip_is_compressed()` validates only the first two bytes, so false positives are possible for malformed files.

## `sources/bpf-next/tools/perf/util/zstd.c`
Purpose: zstd stream wrapper for compressing perf data into record-sized chunks and decompressing stream data back into memory.

Important symbols/configuration: `zstd_init()` seeds `comp_level` and clears stream pointers; `zstd_fini()` frees `ZSTD_{D,C}Stream`; `zstd_compress_stream_to_records()` lazily creates a compression stream, repeatedly calls a caller-supplied `process_header(record, increment)` hook before and after each chunk, and flushes each chunk; `zstd_decompress_stream()` lazily creates a decompression stream and drains input until consumed.

Dependencies: zstd types/functions via `util/compress.h`; logging via `util/debug.h` and `pr_err()`.

Integration role: bridges zstd streaming with perf’s record-oriented storage format by letting the caller prepend/patch record headers around compressed payload fragments.

Risks/study notes: on compression error it falls back to `memcpy(dst, src, src_size)` and returns `src_size`, which preserves data but changes semantics from compressed to raw; there is little explicit capacity validation around `dst_size` after header growth; decompression returns partial output on error instead of a negative errno-style code.

## `sources/bpf-next/tools/power/acpi/Makefile`
Purpose: top-level build dispatcher for ACPI user tools under `tools/power/acpi`.

Important symbols/configuration: `.NOTPARALLEL` forces serialized sub-builds; `all/clean/install/uninstall` recurse into `acpidbg`, `acpidump`, `ec`, and `pfrut` via `$(call descend,tools/$@,...)`.

Dependencies: shared rules/macros from `../../scripts/Makefile.include`.

Integration role: umbrella entrypoint tying several independently-built utilities into the kernel tools tree.

Risks/study notes: serialization may hide latent parallel-build issues but reduces build speed; correctness depends on `Makefile.include`’s `descend` helper.

## `sources/bpf-next/tools/power/acpi/common/cmfsize.c`
Purpose: shared ACPICA helper to get file size from an already-open `FILE *` without disturbing the current position.

Important symbols/configuration: `cm_get_file_size()` saves `ftell()`, seeks to `SEEK_END`, reads size via `ftell()`, restores the old offset, and returns `u32` or `ACPI_UINT32_MAX` on error.

Dependencies: ACPICA headers/types and libc stdio functions.

Integration role: reused by ACPI tools when loading binary table files or reporting output sizes.

Risks/study notes: result truncates to 32 bits; large files silently wrap if the platform `long` exceeds `u32`; error detection/reporting is string-based and not errno-rich.

## `sources/bpf-next/tools/power/acpi/common/getopt.c`
Purpose: ACPICA-local getopt implementation with extra option forms not provided by standard `getopt(3)`.

Important symbols/configuration: globals mirror libc-style parser state (`acpi_gbl_optind`, `acpi_gbl_optarg`, `acpi_gbl_opterr`) plus `acpi_gbl_sub_opt_char`; option suffixes have ACPICA semantics: `:` required arg, `+` optional arg, `^` optional single-char suboption, `|` required single-char suboption.

Dependencies: ACPICA headers and libc string functions.

Integration role: command-line parsing backend for tools like `acpidump`, enabling ACPICA’s historical `-v^`/suboption patterns.

Risks/study notes: state is global and non-reentrant; optional-argument behavior is not POSIX-compatible and can greedily consume the next argv element; `current_char_ptr` makes clustered short options work but complicates reasoning about parser state.

## `sources/bpf-next/tools/power/acpi/os_specific/service_layers/oslinuxtbl.c`
Purpose: Linux-specific ACPICA OSL for discovering, mapping, listing, and copying ACPI tables from firmware memory or sysfs table override directories.

Important symbols/configuration: global table state includes `gbl_rsdp`, `gbl_fadt`, `gbl_rsdt`, `gbl_xsdt`, table-address globals, and a linked list of `osl_table_info`; table sources are `STATIC_TABLE_DIR`, `DYNAMIC_TABLE_DIR`, and EFI systab `EFI_SYSTAB`; public ACPICA hooks are `acpi_os_get_table_by_address()`, `acpi_os_get_table_by_name()`, and `acpi_os_get_table_by_index()`.

Dependencies: `acpidump.h`, ACPICA table helpers like `ap_get_table_length()` and checksum validation, directory iteration APIs from the companion OSL files, and low-level memory mapping via `acpi_os_map_memory()`.

Integration role: core data-acquisition layer for `acpidump`, abstracting BIOS memory vs Linux customized-table files while normalizing table instances and addresses.

Risks/study notes: extensive mutable global state means initialization/order matter; instance assignment for duplicate signatures is heuristic and may warn/renumber mismatches; many paths return `AE_LIMIT` for “not found/no more instances,” so callers must distinguish it carefully from true errors; fixed `PATH_MAX 256` can be tight; table enumeration trusts firmware/sysfs metadata heavily.

## `sources/bpf-next/tools/power/acpi/os_specific/service_layers/osunixdir.c`
Purpose: Unix directory traversal adapter for ACPICA tools.

Important symbols/configuration: `external_find_info` stores directory stream, wildcard, requested type, and a reusable `temp_buffer`; exported APIs are `acpi_os_open_directory()`, `acpi_os_get_next_filename()`, and `acpi_os_close_directory()`.

Dependencies: `dirent.h`, `fnmatch.h`, `stat(2)`, and ACPICA’s `REQUEST_FILE_ONLY` / `REQUEST_DIR_ONLY` conventions.

Integration role: used by `oslinuxtbl.c` to enumerate sysfs/custom ACPI table files.

Risks/study notes: returned filename pointer aliases an internal temp buffer and is invalidated by the next call; the code allocates/free a path string per entry; comments claiming `dir_entry` is “on the stack” are inaccurate but harmless; `dir_pathname` is borrowed, not copied.

## `sources/bpf-next/tools/power/acpi/os_specific/service_layers/osunixmap.c`
Purpose: Unix/Linux physical-memory mapper for ACPICA table access through `/dev/mem`.

Important symbols/configuration: `SYSTEM_MEMORY` is `/dev/mem`; `MMAP_FLAGS` varies by platform; `acpi_os_map_memory()` aligns mappings to page size and returns the requested offset into the mapping; `acpi_os_unmap_memory()` reverses that alignment.

Dependencies: `acpidump.h`, `mmap`, `open`, `close`, `sysconf`, optional `PAGE_SIZE`.

Integration role: low-level backend used by `oslinuxtbl.c` when reading RSDP/RSDT/XSDT/FADT directly from firmware memory.

Risks/study notes: requires root and `/dev/mem` access; direct physical mapping may fail on hardened systems; correct unmap depends on caller passing the original logical pointer and exact length.

## `sources/bpf-next/tools/power/acpi/os_specific/service_layers/osunixxf.c`
Purpose: large Unix OSL implementation for ACPICA utilities, covering init/teardown, output, memory allocation, synchronization, threading, timing, and many stubbed hardware hooks.

Important symbols/configuration: `acpi_os_initialize()` sets output and creates `acpi_gbl_print_lock`; terminal raw-mode helpers are enabled only for `ACPI_EXEC_APP`; many hooks are benign stubs (`acpi_os_read_port`, `acpi_os_write_memory`, interrupt handlers, etc.); semaphore/lock code has both real and `ACPI_SINGLE_THREADED` stub implementations.

Dependencies: ACPICA core headers plus libc, pthreads, semaphores, time APIs, and optional termios.

Integration role: shared runtime substrate for user-space ACPICA tools such as `acpidump` and debugger-oriented applications.

Risks/study notes: many interfaces are intentionally dummy implementations, so reuse outside ACPICA tools would be unsafe; Apple semaphore path prints generated semaphore names to stdout, which is surprising; `acpi_os_execute()` returns `0` rather than an `AE_*` constant on pthread success path; memory mapping hook devolves to identity mapping unless native mapping is enabled.

## `sources/bpf-next/tools/power/acpi/tools/acpidbg/Makefile`
Purpose: build recipe for the `acpidbg` userspace AML debugger interface tool.

Important symbols/configuration: `TOOL=acpidbg`; `vpath` pulls sources from ACPICA driver code, common helpers, service layers, and local dir; `CFLAGS` enable `ACPI_APPLICATION`, `ACPI_SINGLE_THREAD`, and `ACPI_DEBUGGER`; links with `-lpthread`.

Dependencies: shared ACPI tool config/rules in `../../Makefile.config` and `../../Makefile.rules`.

Integration role: packages a small frontend against ACPICA debugger/runtime code imported from the kernel tree.

Risks/study notes: macro selection controls substantial behavior in `osunixxf.c` and related ACPICA code; despite `ACPI_SINGLE_THREAD`, pthread is still linked.

## `sources/bpf-next/tools/power/acpi/tools/acpidbg/acpidbg.c`
Purpose: interactive or batch-mode bridge between user space and kernel ACPI debugger exposed at `/sys/kernel/debug/acpi/acpidbg`.

Important symbols/configuration: circular buffers `acpi_aml_cmd_crc` and `acpi_aml_log_crc` hold command/log traffic; select-loop `acpi_aml_loop()` multiplexes stdin/stdout with the debugfs file; batch mode tracks prompt parsing with states like `ACPI_AML_LOG_START`, `ACPI_AML_PROMPT_STOP`, `ACPI_AML_PROMPT_ROLL`; CLI supports `-b`, `-f`, `-h`.

Dependencies: ACPICA prompt constants, Linux `circ_buf` macros from kernel headers, `select`, `fcntl`, nonblocking I/O.

Integration role: userspace console for sending AML debugger commands and handling prompt-aware batch automation.

Risks/study notes: assumes power-of-two buffer size for `circ_buf`; batch prompt detection is byte-by-byte and tightly coupled to ACPICA prompt characters; nonblocking/stdout changes affect the process globally; error handling is mostly immediate exit.

## `sources/bpf-next/tools/power/acpi/tools/acpidump/Makefile`
Purpose: build/install recipe for `acpidump`.

Important symbols/configuration: `TOOL_OBJS` aggregates ACPICA utility objects plus local OSLs and helpers such as `oslinuxtbl.o`, `cmfsize.o`, `getopt.o`; `CFLAGS += -DACPI_DUMP_APP -I.`; installs man page `acpidump.8`.

Dependencies: ACPICA sources from kernel tree via `vpath`, plus shared tool rules.

Integration role: defines the complete link set that turns ACPICA core code and Linux-specific OSL pieces into the table-dumping utility.

Risks/study notes: object list shows the real dependency surface of `acpidump`; missing any OSL helper would break runtime table discovery or formatting.

## `sources/bpf-next/tools/power/acpi/tools/acpidump/acpidump.h`
Purpose: central header for `acpidump`, declaring globals, action types, FADT size constants, and file/table helper APIs.

Important symbols/configuration: `_DECLARE_GLOBALS` controls `EXTERN`/`INIT_GLOBAL`; global flags include `gbl_summary_mode`, `gbl_binary_mode`, `gbl_dump_customized_tables`, `gbl_do_not_dump_xsdt`, `gbl_rsdp_base`; action kinds are `AP_DUMP_ALL_TABLES`, `AP_DUMP_TABLE_BY_*`; FADT offset-based size guards protect DSDT/FACS/X* address access.

Dependencies: ACPICA headers `accommon.h`, `actables.h`, `acapps.h`.

Integration role: shared contract across `apmain`, `apdump`, `apfiles`, and Linux OSL code.

Risks/study notes: global-state design simplifies old ACPICA code but makes side effects pervasive; FADT size macros are critical to avoiding out-of-bounds access in firmware tables.

## `sources/bpf-next/tools/power/acpi/tools/acpidump/apdump.c`
Purpose: core dumping logic for ACPI tables from memory or files.

Important symbols/configuration: `ap_is_valid_header()` validates nameseg and minimum length; `ap_is_valid_checksum()` special-cases RSDP; `ap_get_table_length()` dispatches between normal tables and RSDP; `ap_dump_table_buffer()` prints summary, writes binary output, or emits `acpixtract`-compatible hex dumps with 64-bit addresses; higher-level entry points dump all tables, by address, by name, or from file.

Dependencies: `acpidump.h`, ACPICA checksum/string helpers, and OSL table lookup hooks.

Integration role: converts table blobs returned by OSL/file layers into user-visible outputs.

Risks/study notes: file-path dumping trusts `table->length` after only limited validation; `AP_MAX_ACPI_FILES` hard-stops enumeration; checksum failures are warnings, not fatal.

## `sources/bpf-next/tools/power/acpi/tools/acpidump/apfiles.c`
Purpose: file I/O helpers for `acpidump` output redirection, binary table writing, and reading tables from local files.

Important symbols/configuration: `ap_open_output_file()` prompts before overwrite unless EFI builds suppress it; `ap_write_to_binary_file()` derives lowercase filenames from table signatures plus instance suffixes and `FILE_SUFFIX_BINARY_TABLE`; `ap_get_table_from_file()` loads the entire file into zeroed memory using `cm_get_file_size()`.

Dependencies: `acpidump.h`, libc stdio/stat, and `cm_get_file_size()`.

Integration role: isolates file-handling policy from the dump/OSL logic.

Risks/study notes: overwrite prompt is interactive and blocks automation; filename construction assumes 4-char signatures; full-file reads are memory-heavy; `output_filename` stores the caller’s pointer, not a copied string.

## `sources/bpf-next/tools/power/acpi/tools/acpidump/apmain.c`
Purpose: `acpidump` main program and option dispatcher.

Important symbols/configuration: `AP_SUPPORTED_OPTIONS` uses ACPICA getopt extensions, notably `v^`; `action_table` defers table operations so mixed `-a/-f/-n` options execute in order after global flags are processed; `-x` once disables XSDT use, twice disables XSDT dumping too; default behavior inserts `AP_DUMP_ALL_TABLES`.

Dependencies: `acpidump.h`, ACPICA init/output macros, custom getopt globals/functions, and dump/file helpers.

Integration role: top-level CLI orchestration over the lower-level table acquisition and formatting stack.

Risks/study notes: action-table overflow check is off-by-one style (`current_action > AP_MAX_ACTIONS` after increment), so the last valid insertion path deserves scrutiny; global flags alter later OSL behavior significantly.

## `sources/bpf-next/tools/power/acpi/tools/ec/Makefile`
Purpose: minimal build recipe for the EC debug utility.

Important symbols/configuration: `TOOL=ec`, single object `ec_access.o`.

Dependencies: shared ACPI tool build config/rules.

Integration role: packages a standalone embedded-controller access utility alongside other ACPI tools.

Risks/study notes: none in the Makefile itself beyond the standard shared-rule dependency.

## `sources/bpf-next/tools/power/acpi/tools/ec/ec_access.c`
Purpose: user-space tool for dumping, reading, or writing embedded controller bytes via debugfs.

Important symbols/configuration: target path is `SYSFS_PATH "/sys/kernel/debug/ec/ec0/io"`; modes are selected with `-r`, `-b`, `-w/-v`, optional `-s` sleep for change highlighting; `dump_ec()` prints a hex table and optionally marks changed bytes with `*`.

Dependencies: POSIX file I/O, GNU `getopt`, `err(3)`, and `basename()`.

Integration role: direct debug/inspection frontend for kernel EC debugfs support.

Risks/study notes: requires debugfs and sufficient privileges; validation rejects `write_value >= 255`, so `0xff` is incorrectly disallowed despite help text saying values up to `0xff` are valid; `usage()` exits immediately, making some later prints unreachable; hardcoded `ec0` limits multi-EC systems.

## `sources/bpf-next/tools/power/acpi/tools/pfrut/Makefile`
Purpose: build/install recipe for the platform firmware runtime update tool.

Important symbols/configuration: adds `-Wall -O2`, defines `PFRUT_HEADER` to a quoted UAPI header path, links `-luuid`, installs `pfrut.8`.

Dependencies: shared ACPI tool rules and Linux UAPI header `include/uapi/linux/pfrut.h`.

Integration role: ties a userspace utility to kernel PFR update/telemetry ioctl ABI.

Risks/study notes: compile-time include path is injected via macro, so header layout changes would break the build.

## `sources/bpf-next/tools/power/acpi/tools/pfrut/pfrut.c`
Purpose: root-only utility for platform firmware runtime update staging/activation and telemetry retrieval via `/dev/acpi_pfr_update0` and `/dev/acpi_pfr_telemetry0`.

Important symbols/configuration: option parser supports update actions (`--load`, `--stage`, `--activate`, `--update`, `--query`, `--setrev`) and telemetry (`--getloginfo`, `--type`, `--level`, `--read`, `--setrevlog`); validation helpers restrict log levels/types/revisions; firmware capsule is mmapped and written to the update device; telemetry is fetched via ioctls and optional mmap.

Dependencies: Linux ioctl/mmap APIs, `uuid/uuid.h`, and PFR UAPI structures/ioctls from `pfrut.h`.

Integration role: userspace ABI exerciser for the kernel PFR drivers, including both control plane and log retrieval.

Risks/study notes: global mutable CLI state is loose; `PFRT_LOG_IOC_SET_INFO` is called even if no telemetry fields were explicitly changed, with unset fields initialized to `-1`, so driver semantics matter; output treats telemetry as a NUL-terminated string after copying arbitrary bytes, which may be wrong for binary logs.

## `sources/bpf-next/tools/power/cpupower/Makefile`
Purpose: main build/install system for `cpupower`, `libcpupower`, optional translations, and optional `cpufreq-bench`.

Important symbols/configuration: configurable knobs include `DEBUG`, `V`, `NLS`, `CPUFREQ_BENCH`, `STATIC`, `SYSTEMD`; builds shared or static `libcpupower`; uses `version-gen.sh`; installs CLI, library, headers, bash completion, service files, and man pages; language catalogs come from `po/*.po`.

Dependencies: gcc/binutils, optional gettext tools, `-lpci`, `-lrt`, and local lib/utils sources.

Integration role: central packaging logic for all cpupower userland pieces.

Risks/study notes: build behavior changes a lot with `STATIC` and `DEBUG`; install/uninstall paths are hand-maintained and could drift; some uninstall paths look stale (`${bindir}/utils/cpupower`).

## `sources/bpf-next/tools/power/cpupower/bench/Makefile`
Purpose: subordinate build file for the `cpufreq-bench` microbenchmark.

Important symbols/configuration: refuses standalone invocation; links either directly against `libcpupower` or static object files; injects `DEFAULT_CONFIG_FILE` path at compile time; installs executable, helper scripts, README, and sample config.

Dependencies: parent `cpupower` Makefile exports toolchain/config, plus libcpupower and `-lm`.

Integration role: optional benchmark component controlled by `CPUFREQ_BENCH`.

Risks/study notes: assumes parent make orchestrates `O=` output structure correctly; static mode duplicates core lib objects into the benchmark binary.

## `sources/bpf-next/tools/power/cpupower/bench/benchmark.c`
Purpose: benchmark engine comparing load timing under `performance` versus a configurable governor.

Important symbols/configuration: `calculate_timespace()` calibrates how many `ROUNDS()` iterations roughly match a target load time; `start_benchmark()` loops through rounds/cycles, switches governors, performs sleep+load cycles, logs average times, and reports performance ratio.

Dependencies: `config.h`, `system.h`, `benchmark.h`, math-based `ROUNDS()` macro, and libcpupower governor-changing helpers.

Integration role: core measurement workload used by `cpufreq-bench`.

Risks/study notes: calibration is heuristic and repeated only four times; timing subtracts sleep duration but not other overhead; governor switches happen synchronously and may fail or have settling delays that skew results.

## `sources/bpf-next/tools/power/cpupower/bench/benchmark.h`
Purpose: benchmark interface plus the synthetic CPU-load macro.

Important symbols/configuration: `ROUNDS(x)` performs a heavy floating-point/transcendental loop using `pow`, `sqrt`, and `atan2`; `start_benchmark()` is the public entry.

Dependencies: math library at link time.

Integration role: shared contract between the benchmark engine and its callers.

Risks/study notes: macro-based workload has side-effect-free-looking casts solely to burn CPU; numerical choices are arbitrary and architecture/libm dependent, so calibration portability matters.

## `sources/bpf-next/tools/power/cpupower/bench/config.h`
Purpose: constants and debug helpers for `cpufreq-bench`.

Important symbols/configuration: `GAUGECOUNT` seeds calibration; `SCHEDULER` defaults to `SCHED_OTHER`; `PRIORITY_*` derive from scheduler limits; `dprintf` becomes `printf` only under `DEBUG`.

Dependencies: scheduler macros/functions from system headers indirectly used by consumers.

Integration role: central compile-time tuning shared across benchmark modules.

Risks/study notes: `PRIORITY_HIGH/LOW` are evaluated macros, not constants; the debug macro name collides conceptually with POSIX `dprintf`.

## `sources/bpf-next/tools/power/cpupower/bench/cpufreq-bench_plot.sh`
Purpose: helper script generating gnuplot graphs from benchmark log files.

Important symbols/configuration: creates temp workspace via `mktemp -d`; supports `-o`, `-t`, `-p`; validates logs loosely with `awk`; writes gnuplot script and derived data files, then runs `gnuplot`.

Dependencies: bash, `grep`, `awk`, `gnuplot`, and the benchmark’s six-column log format.

Integration role: post-processing/visualization companion for `cpufreq-bench`.

Risks/study notes: extensive backtick/word-splitting style and unquoted expansions are fragile for paths with spaces; it assumes load time equals sleep time for correct plots; temporary directory cleanup happens only on normal exit.

## `sources/bpf-next/tools/power/cpupower/bench/cpufreq-bench_script.sh`
Purpose: automation script for sweeping ondemand governor tunables and generating plots.

Important symbols/configuration: loops over `UP_THRESHOLD` and `SAMPLING_RATE`, writes sysfs governor knobs, runs `cpufreq-bench`, then composes plot commands with `cpufreq-bench_plot.sh`.

Dependencies: root/sysfs write access, ondemand governor availability, benchmark binary, plotting script.

Integration role: canned experiment harness for specific governor-tuning studies.

Risks/study notes: uses `eval` on constructed commands; hardcoded sysfs paths assume `cpu0` ondemand tunables; no error handling around benchmark failures or missing directories.

## `sources/bpf-next/tools/power/cpupower/bench/example.cfg`
Purpose: sample configuration file consumed by `prepare_config()`.

Important symbols/configuration: sets initial sleep/load to 50 ms, CPU 0, `LOW` priority, output path `/var/log/cpufreq-bench`, 20 cycles, 40 rounds, governor `ondemand`.

Dependencies: parsed by `parse.c`’s simple `key = value` loader.

Integration role: documented baseline/default experiment profile for users.

Risks/study notes: assumes writable output directory and ondemand governor presence.

## `sources/bpf-next/tools/power/cpupower/bench/main.c`
Purpose: CLI frontend for `cpufreq-bench`.

Important symbols/configuration: long/short options map to output path, initial timings, step sizes, CPU, governor, priority, config file, cycles, rounds, verbosity; it builds a default config, optionally overlays config file and CLI values, prepares system state, then runs the benchmark.

Dependencies: `parse.h`/`system.h`/`benchmark.h`, `getopt_long`, and the benchmark/runtime helpers.

Integration role: entrypoint binding config parsing, privilege-sensitive setup, and measurement execution.

Risks/study notes: parse order means later CLI options override defaults and config-file values only if supplied after `-f`; `strncpy(config->governor, optarg, 14)` in the CLI path lacks explicit NUL termination unlike config-file parsing.

## `sources/bpf-next/tools/power/cpupower/bench/parse.c`
Purpose: config parsing and logfile preparation for `cpufreq-bench`.

Important symbols/configuration: `string_to_prio()` maps textual priorities; `prepare_output()` ensures the directory exists and creates a timestamped logfile, optionally including uname node/release; `prepare_default_config()` seeds defaults and optionally loads `DEFAULT_CONFIG_FILE`; `prepare_config()` parses `key = value` lines.

Dependencies: stdio/stdlib, `uname`, `mkdir`, directory APIs, `parse.h`, `config.h`.

Integration role: common setup layer shared by the benchmark main program.

Risks/study notes: `prepare_output()` calls `closedir(dir)` even when `opendir()` failed and `dir` is `NULL`; config-file parse on failure frees the passed `config`, which is surprising ownership behavior; setting `output` from config opens a new file without closing a prior non-stdout handle.

## `sources/bpf-next/tools/power/cpupower/bench/parse.h`
Purpose: data model and parser API for the benchmark.

Important symbols/configuration: `struct config` holds timing parameters, CPU, governor, priority enum, verbosity, and `FILE *output`; public helpers are `string_to_prio()`, `prepare_output()`, `prepare_config()`, `prepare_default_config()`.

Dependencies: implicitly requires `FILE` and scheduler-priority semantics from consumers.

Integration role: shared schema between CLI, parser, benchmark logic, and system-prep code.

Risks/study notes: `output_filename` is documented but not populated in the visible implementation; `governor[15]` is small and easy to truncate.

## `sources/bpf-next/tools/power/cpupower/bench/system.c`
Purpose: runtime/system helper layer for benchmark timing, governor switching, CPU affinity, and scheduling priority.

Important symbols/configuration: `get_time()` returns epoch microseconds; `set_cpufreq_governor()` relies on libcpupower; `set_cpu_affinity()` and `set_process_priority()` adjust the benchmark process; `prepare_user()` estimates run duration; `prepare_system()` applies affinity/priority from config.

Dependencies: sched APIs, `cpufreq.h`, `cpupower.h`, and benchmark config headers.

Integration role: isolates system interaction from the core benchmark loop.

Risks/study notes: priority changes use `SCHED_OTHER`, so “high/low” may not mean real RT priority; duration estimate includes a suspicious extra `config->load + ... * 4` term and is only approximate.

## `sources/bpf-next/tools/power/cpupower/bench/system.h`
Purpose: declarations for benchmark system helpers.

Important symbols/configuration: exposes time getter, governor/affinity/priority setters, and `prepare_user()/prepare_system()`.

Dependencies: `parse.h` for `struct config`.

Integration role: small header glue across benchmark modules.

Risks/study notes: none beyond the semantics of the implementation functions.

## `sources/bpf-next/tools/power/cpupower/bindings/python/Makefile`
Purpose: build/install rules for SWIG-generated Python bindings around `libcpupower`.

Important symbols/configuration: checks for `swig` and `python-config`; generates `raw_pylibcpupower_wrap.c` from `raw_pylibcpupower.swg`, compiles PIC object, links `_raw_pylibcpupower.so`, installs into Python’s site-packages.

Dependencies: existing installed `libcpupower`, SWIG, Python dev tooling.

Integration role: optional language binding layer over the C library.

Risks/study notes: assumes `make install-lib` already happened; `PY_INCLUDE` only uses the first include token from `python-config --includes`, which may be insufficient on some platforms.

## `sources/bpf-next/tools/power/cpupower/bindings/python/test_raw_pylibcpupower.py`
Purpose: ad hoc smoke test/example for the Python bindings.

Important symbols/configuration: exercises `cpuidle_state_count`, `cpuidle_state_disable`, `cpuidle_is_state_disabled`, and `get_cpu_topology()`; uses Python `match` to interpret return codes.

Dependencies: generated module `raw_pylibcpupower`, kernel cpuidle/sysfs support, often root for state toggling.

Integration role: demonstrative consumer validating that basic binding calls work.

Risks/study notes: it mutates C-state state on the local machine; not structured as an automated test framework; behavior varies widely on VMs and systems without cpuidle write support.

## `sources/bpf-next/tools/power/cpupower/cpupower-completion.sh`
Purpose: bash completion for `cpupower` subcommands and selected arguments.

Important symbols/configuration: subcommand-specific completers `_frequency_info`, `_frequency_set`, `_idle_info`, `_idle_set`, `_set`, `_monitor`; top-level `_cpupower` dispatches based on command position and optional `-c/--cpu`.

Dependencies: bash completion environment and sysfs paths for available governors/frequencies.

Integration role: shell UX layer for the main CLI.

Risks/study notes: some command substitutions are single-quoted inside `compgen -W`, so they may not execute as intended; hardcoded command list omits some installed subcommands such as `powercap-info`.

## `sources/bpf-next/tools/power/cpupower/cpupower-service.conf`
Purpose: sample environment file for the `cpupower.service` systemd unit.

Important symbols/configuration: commented options for governor, min/max frequency, fixed frequency, perf bias, and EPP.

Dependencies: consumed by `cpupower.sh` through `EnvironmentFile=` in the service unit.

Integration role: declarative config layer for boot-time application of cpupower settings.

Risks/study notes: comments are the only validation; users can easily set conflicting options, though `cpupower.sh` gives fixed `FREQ` precedence.

## `sources/bpf-next/tools/power/cpupower/cpupower.service.in`
Purpose: systemd unit template for applying cpupower settings at boot.

Important symbols/configuration: `ConditionVirtualization=!container`; `EnvironmentFile=-___CDIR___cpupower-service.conf`; `ExecStart=___LDIR___/cpupower`; placeholders are rewritten by the Makefile.

Dependencies: systemd and the installed `cpupower.sh` helper.

Integration role: OS integration point for persistent policy application.

Risks/study notes: relies on install-time `sed` substitution; failure modes are mostly delegated to the shell helper’s exit status.

## `sources/bpf-next/tools/power/cpupower/cpupower.sh`
Purpose: shell helper executed by the systemd unit to apply configured cpupower settings.

Important symbols/configuration: if `FREQ` is set it calls `cpupower frequency-set -f`; otherwise applies governor/min/max; then optionally applies `PERF_BIAS` and `EPP`; `ESTATUS` accumulates failure.

Dependencies: installed `cpupower` binary and environment variables from `cpupower-service.conf`.

Integration role: bridges static service config into concrete cpupower CLI invocations.

Risks/study notes: assumes CLI syntax and subcommands remain stable; output is discarded, so debugging failures requires checking journal/exit code.

## `sources/bpf-next/tools/power/cpupower/debug/i386/Makefile`
Purpose: build/install rules for legacy x86 cpufreq debug utilities.

Important symbols/configuration: builds `centrino-decode`, `dump_psb`, `intel_gsic`, and `powernow-k8-decode`; `intel_gsic` links `-llrmi`.

Dependencies: system compiler and optional LRMI library.

Integration role: developer/debug extras outside the main cpupower CLI.

Risks/study notes: architecture- and privilege-specific tools; standalone binaries are not integrated with libcpupower.

## `sources/bpf-next/tools/power/cpupower/debug/i386/centrino-decode.c`
Purpose: decode SpeedStep/Centrino performance status either from live MSR `0x198` or from a passed raw value.

Important symbols/configuration: `rdmsr()` reads `/dev/cpu/%d/msr`; `decode()` interprets multiplier and millivolts from the low 16 bits; `main()` treats arguments `< MCPU` as CPU IDs and larger values as raw MSR content.

Dependencies: MSR device access and root privileges for live reads.

Integration role: diagnostic aid for older Intel frequency scaling hardware.

Risks/study notes: argument disambiguation is crude; `lseek(fd, msr, SEEK_CUR)` is unusual but works from offset 0; limited to CPUs `< 32`.

## `sources/bpf-next/tools/power/cpupower/debug/i386/dump_psb.c`
Purpose: scan BIOS memory for AMD PowerNow PSB/PST tables and decode supported states.

Important symbols/configuration: mmaps `/dev/mem` from `0xc0000` to `0x100000`; looks for signature `"AMDK7PNOW!"`; decodes `psb_header`, `pst_header`, FID-to-multiplier and VID-to-voltage tables; options include `--numpst` and `--relevant`.

Dependencies: root access to `/dev/mem`, `mmap`, getopt_long.

Integration role: low-level firmware inspection tool for older AMD cpufreq platforms.

Risks/study notes: directly scans physical BIOS memory; parser trusts packed structures from firmware; option table marks `numpst` as `no_argument` despite code expecting an argument.

## `sources/bpf-next/tools/power/cpupower/debug/i386/intel_gsic.c`
Purpose: query BIOS support for Intel GSIC/SpeedStep SMI calls via real-mode interrupt 0x15.

Important symbols/configuration: uses LRMI, sets `eax=0x0000E980` and `edx=0x47534943`, invokes `LRMI_int(0x15, &r)`, then decodes returned ports/flags if the signature matches.

Dependencies: `lrmi.h` and a system permitting such BIOS interrupt emulation.

Integration role: niche debug tool for old BIOS/SpeedStep interactions.

Risks/study notes: obsolete hardware/firmware assumptions; mostly informative output with no strong error taxonomy.

## `sources/bpf-next/tools/power/cpupower/debug/i386/powernow-k8-decode.c`
Purpose: decode AMD K8 PowerNow FID/VID from live MSR `0xc0010042`.

Important symbols/configuration: `get_fidvid()` reads `MSR_FIDVID_STATUS`; helpers map FID to MHz and VID to mV; `main()` defaults to CPU 0 or accepts a CPU number.

Dependencies: MSR device access and root privileges.

Integration role: counterpart to `centrino-decode` for older AMD systems.

Risks/study notes: limited to 32 CPUs; conversion formulas are hardware-specific and not general across families.

## `sources/bpf-next/tools/power/cpupower/debug/kernel/Makefile`
Purpose: out-of-tree-ish kernel module build wrapper for cpufreq debug modules.

Important symbols/configuration: points `KDIR` to running-kernel build tree; conditionally builds `cpufreq-test_tsc.o` when `CONFIG_X86_TSC` is `y`; `install` copies modules to `/lib/modules/$(uname -r)/cpufrequtils/` and runs `depmod`.

Dependencies: kernel build tree and module toolchain.

Integration role: developer-only kernel-side instrumentation companion to user-space debug tools.

Risks/study notes: depends on build-time `CONFIG_X86_TSC` visibility in make environment; install path is custom, not standard extras.

## `sources/bpf-next/tools/power/cpupower/debug/kernel/cpufreq-test_tsc.c`
Purpose: kernel test module checking whether TSC-based delays remain consistent across cpufreq transitions by comparing against the ACPI PM timer.

Important symbols/configuration: `read_pmtmr()` triple-reads the PM timer to avoid chipset anomalies; module init locates the PM timer via FADT, loops with `mdelay(100)`, logs `diff_pmtmr` and `diff_tsc`, then returns `-ENODEV` intentionally.

Dependencies: kernel ACPI globals/FADT, `rdtsc`, x86 I/O access.

Integration role: diagnostic module for kernel developers investigating cpufreq notifier/TSC issues.

Risks/study notes: intentionally never stays loaded; only meaningful on ACPI-enabled x86 with TSC clock source expectations; heavy reliance on old ACPI internals and timing assumptions.

## `sources/bpf-next/tools/power/cpupower/debug/x86_64/Makefile`
Purpose: x86_64 build wrapper reusing selected i386 debug sources.

Important symbols/configuration: builds only `centrino-decode` and `powernow-k8-decode` from the sibling i386 sources.

Dependencies: standard compiler and the reused source files.

Integration role: provides 64-bit builds of the MSR-decoding tools without duplicating code.

Risks/study notes: excludes BIOS-memory/LRMI tools that are less applicable or harder to support on x86_64.

## `sources/bpf-next/tools/power/cpupower/lib/acpi_cppc.c`
Purpose: libcpupower helper for reading ACPI CPPC metrics from sysfs.

Important symbols/configuration: `acpi_cppc_value_files[]` maps enum values to files such as `highest_perf`, `nominal_freq`, `wraparound_time`; `acpi_cppc_get_data()` reads and parses an unsigned long.

Dependencies: `cpupower_intern.h` for sysfs helpers/path constants and `acpi_cppc.h` for enum definitions.

Integration role: exposes CPPC information to higher-level cpupower features without duplicating sysfs parsing.

Risks/study notes: returns `0` for both legitimate zero values and errors; `errno` is not reset before `strtoull`, so stale `ERANGE` could mislead parsing if earlier code set it.

## `sources/bpf-next/tools/power/cpupower/lib/acpi_cppc.h`
Purpose: public enum/API declaration for ACPI CPPC data access.

Important symbols/configuration: `enum acpi_cppc_value` enumerates readable files; `acpi_cppc_get_data()` is the sole public function.

Dependencies: none beyond standard inclusion.

Integration role: small library surface for CPPC-aware callers.

Risks/study notes: API is intentionally narrow and lossy because it returns only `unsigned long`.

## `sources/bpf-next/tools/power/cpupower/lib/cpufreq.c`
Purpose: major libcpupower implementation for cpufreq sysfs discovery and control.

Important symbols/configuration: layered helpers read/write under `/sys/devices/system/cpu/cpuX/cpufreq`; APIs cover current/hardware frequency, transition latency, EPP string, hardware limits, driver/governor/policy, available governors/frequencies/boost states, related/affected CPUs, stats, transition count, policy modification, and setting a fixed userspace frequency.

Dependencies: `cpufreq.h`, `cpupower_intern.h`, libc file/string APIs.

Integration role: primary userspace abstraction over the kernel cpufreq sysfs ABI, used both by the `cpupower` CLI and bindings.

Risks/study notes: many parsers return `0` on error and on legitimate zero values; linked-list builders manually parse space/newline-separated sysfs files and have repetitive error cleanup; governor validation is conservative and length-limited to 19 chars; `cpufreq_set_frequency()` switches to `userspace` governor opportunistically, which changes system policy as a side effect.

## `sources/bpf-next/tools/power/cpupower/lib/cpufreq.h`
Purpose: public libcpufreq/libcpupower header for cpufreq operations and data structures.

Important symbols/configuration: defines `cpufreq_policy`, linked-list structs for governors/frequencies/CPU sets/stats, and the full read/write API surface.

Dependencies: usable from C and C++ via `extern "C"` guards.

Integration role: external ABI for cpufreq-related libcpupower consumers, including the main CLI and bindings.

Risks/study notes: ownership rules are manual and scattered (`put_*` functions must be paired correctly); several APIs return `0`/`NULL` on failure rather than detailed errors.

## `sources/bpf-next/tools/power/cpupower/lib/cpuidle.c`
Purpose: libcpupower implementation for cpuidle state and cpuidle-global sysfs access.

Important symbols/configuration: per-state helpers read/write under `cpuX/cpuidle/stateY`; public APIs expose state count, name/desc, latency/residency/usage/time, enable/disable support, and global governor/driver strings; disable support is feature-detected by the presence of the `disable` file.

Dependencies: `cpuidle.h` and `cpupower_intern.h`.

Integration role: cpuidle-facing half of libcpupower, used by CLI and Python bindings.

Risks/study notes: return conventions are mixed (`0`, negative sentinel codes, or empty pointers); `cpuidle_state_count()` walks `stateN` directories iteratively and assumes contiguous numbering; global governor accessor prefers `current_governor_ro` over writable `current_governor`.

## `sources/bpf-next/tools/power/cpupower/lib/cpuidle.h`
Purpose: public header for cpuidle-related libcpupower APIs.

Important symbols/configuration: declares state inspection/mutation functions and getters for current cpuidle governor and driver.

Dependencies: none beyond standard inclusion.

Integration role: external ABI used by CLI tools and generated bindings.

Risks/study notes: header exposes the unusual negative return-code contract for disable-related functions only by convention, not by named constants.

## `sources/bpf-next/tools/power/cpupower/lib/cpupower.c`
Purpose: shared low-level libcpupower utilities for sysfs I/O, CPU online status, and topology discovery.

Important symbols/configuration: `cpupower_read_sysfs()` / `cpupower_write_sysfs()` centralize buffered sysfs access; `cpupower_is_cpu_online()` handles systems with and without `cpuX/online`; `get_cpu_topology()` reads `physical_package_id`, `core_id`, and `core_cpus_list`, then sorts/counts cores/packages.

Dependencies: `cpupower.h`, `cpupower_intern.h`, stat/access/qsort/sysconf APIs.

Integration role: common substrate used by higher-level cpufreq/cpuidle code and exposed directly for topology consumers.

Risks/study notes: `CPULIST_BUFFER` is only 5 bytes, so `core_cpus_list` can truncate on many real systems; topology counting/sorting depends on truncated strings, which can miscount cores/threads; `threads` in `struct cpupower_topology` is never populated here.

## `sources/bpf-next/tools/power/cpupower/lib/cpupower.h`
Purpose: public topology/CPU-online API header for libcpupower.

Important symbols/configuration: `struct cpupower_topology` and `struct cpuid_core_info` describe packages/cores and per-CPU placement; exports `get_cpu_topology()`, `cpu_topology_release()`, and `cpupower_is_cpu_online()`.

Dependencies: C/C++ linkage guards.

Integration role: lightweight external ABI for topology queries, used in the Python example and potentially CLI/reporting code.

Risks/study notes: `CPULIST_BUFFER` is defined here as 5, exposing a notable size constraint into the ABI struct layout.

## `sources/bpf-next/tools/power/cpupower/lib/cpupower_intern.h`
Purpose: internal libcpupower utility header.

Important symbols/configuration: `PATH_TO_CPU`, `MAX_LINE_LEN`, `SYSFS_PATH_MAX`; declarations for path validation and sysfs read/write helpers.

Dependencies: intended for internal library compilation, not external consumers.

Integration role: shared constant/function hub used across `cpufreq.c`, `cpuidle.c`, `acpi_cppc.c`, and `cpupower.c`.

Risks/study notes: `SYSFS_PATH_MAX 255` is a hardcoded local limit, not the system `PATH_MAX`.

## `sources/bpf-next/tools/power/cpupower/lib/powercap.c`
Purpose: libcpupower implementation for Intel RAPL powercap sysfs discovery and zone traversal.

Important symbols/configuration: reads top-level enable state and hardcodes driver identity as `intel-rapl`; `sysfs_powercap_get64_val()` reads `power_uw`, `energy_uj`, and max ranges; `powercap_read_zone()` recursively walks child directories named `intel-rapl:*`, filling a `powercap_zone` tree; `powercap_init_zones()` seeds the root at `intel-rapl/intel-rapl:0`; `powercap_walk_zones()` applies a callback recursively.

Dependencies: `powercap.h` plus dirent/stat/sysfs helpers implemented locally.

Integration role: provides tree-structured access to the kernel powercap/RAPL sysfs ABI for cpupower reporting.

Risks/study notes: implementation is explicitly hardcoded for Intel RAPL and not generic powercap; some path handling uses `strcat` on fixed buffers and depends on conservative path sizes; child discovery mixes `stat()` and `fstatat()` oddly; setter functions are stubs returning success-like values without doing work.
