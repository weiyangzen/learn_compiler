## `sources/bpf-next/tools/perf/tests/topology.c`
Purpose: regression test for `perf_session` header topology parsing and CPU aggregation helpers by writing a temporary `perf.data` header with `HEADER_CPU_TOPOLOGY`, `HEADER_NRCPUS`, and `HEADER_ARCH`, then reopening it. Important symbols are `get_temp`, `session_write_header`, `check_cpu_topology`, `test__session_topology`, and the `aggr_cpu_id__{cpu,core,die,socket,node}` checks against `perf_env->cpu`; it depends on session/evlist/cpumap/target infrastructure and skips on known arch/platform topology limitations (`s390`, `aarch64`, `ppc64le`). Risk/study notes: behavior is architecture-dependent, uses `/tmp` temp files and online CPU maps, and validates node/core/socket/die semantics only when header parsing succeeded.

## `sources/bpf-next/tools/perf/tests/unit_number__scnprintf.c`
Purpose: tiny unit test for `unit_number__scnprintf`, asserting exact string formatting for byte-scaled values like `1B`, `10K`, `20M`, `30G`, and `0B`. Dependencies are minimal (`tests.h`, `units.h`, `debug.h`); risk is intentional brittleness to formatting changes because it compares exact strings rather than ranges or locale-neutral variants.

## `sources/bpf-next/tools/perf/tests/util.c`
Purpose: bundles utility tests for `strreplace_chars` and the local BLAKE2s implementation used by perf. Important symbols are `test_strreplace`, `test_blake2s`, `MAX_DATA_LEN`, `HASH_LEN`, and the fixed `expected_hash_of_hashes`; dependencies include `util/blake2s.h` and libc string/memory routines. Risk/study notes: the BLAKE2s test is stronger than a single vector because it checks split-update consistency and an aggregate hash-of-hashes, but it is still scoped to the 20-byte digest size perf currently uses.

## `sources/bpf-next/tools/perf/tests/vmlinux-kallsyms.c`
Purpose: compares symbols and module maps loaded from a matched `vmlinux` against `/proc/kallsyms` to detect mismatches in perf’s kernel symbol ingestion. Key pieces are `is_ignored_symbol`, the three map-comparison callbacks, and `test__vmlinux_matches_kallsyms`; dependencies span `machine`, `map`, `dso`, `symbol`, map iteration helpers, and generated relocation/unmap behavior via `map__unmap_ip`. Risk/study notes: this test is highly environment-sensitive, skips when kernel maps or matching `vmlinux` cannot be loaded, tolerates some end-address skew and many arch-specific symbol naming artifacts, and only promotes obvious missing-symbol cases to failure.

## `sources/bpf-next/tools/perf/tests/workloads/brstack.c`
Purpose: synthetic workload for branch stack sampling, deliberately emitting conditional branches, direct calls, indirect calls, and returns. Important symbols are `brstack_bar`, `brstack_foo`, `brstack_bench`, `BENCH_RUNS`, and `DEFINE_WORKLOAD(brstack)`; risk is that optimizer behavior could reduce the intended branch pattern if surrounding build flags change.

## `sources/bpf-next/tools/perf/tests/workloads/code_with_type.c`
Purpose: C-side harness for a mixed-language workload that repeatedly calls Rust code while a signal/alarm controls runtime. Important symbols are `extern void test_rs(uint count)`, `done`, `sighandler`, and `code_with_type`; dependencies are POSIX signals, `pthread_setname_np`, and the Rust object providing `test_rs`. Study note: comments clarify the split of responsibility, with signal handling intentionally kept in C because Rust stdlib signal handling is avoided.

## `sources/bpf-next/tools/perf/tests/workloads/code_with_type.rs`
Purpose: Rust workload body intended to surface data type information in profiling output by operating on a named `Buf` struct containing integer and `String` fields. Important symbols are `Buf` and exported `#[no_mangle] pub extern "C" fn test_rs(count: u32)`; integration is direct FFI from the C harness. Risk/study notes: `data2` is initialized but otherwise unused, so the value is mainly there to create a richer type layout for profiling rather than meaningful business logic.

## `sources/bpf-next/tools/perf/tests/workloads/datasym.c`
Purpose: workload for data-symbol profiling, repeatedly reading and writing fields of a cacheline-aligned global buffer in `.data`. Important symbols are `struct buf`, `workload_datasym_buf1`, `done`, and `datasym`; dependencies are only basic signal/alarm handling. Study note: the branch on `data1 == 123` is deliberate noise to avoid Arm N1 SPE sampling bias, so the loop shape matters for test reliability.

## `sources/bpf-next/tools/perf/tests/workloads/inlineloop.c`
Purpose: workload for inline-stack/unwind behavior, forcing `leaf` and `middle` to inline into a non-inlined `parent` while spinning until a signal fires. Important symbols are `leaf`, `middle`, `parent`, `done`, and `a`; risk is strong dependence on compiler honoring `always_inline`/`noinline` attributes as expected.

## `sources/bpf-next/tools/perf/tests/workloads/landlock.c`
Purpose: syscall-argument workload for `landlock_add_rule`, added because it exercises enum-like arguments in `perf trace` augmentation. Important symbols are the fallback syscall number and local definitions for `LANDLOCK_*` constants and attr structs, plus two `syscall(__NR_landlock_add_rule, ...)` invocations; integration role is trace decoding rather than functional Landlock enforcement. Risk/study notes: it intentionally ignores syscall results and carries compatibility shims for systems lacking modern `<linux/landlock.h>`.

## `sources/bpf-next/tools/perf/tests/workloads/leafloop.c`
Purpose: minimal parent→leaf call chain with a hot leaf loop, meant for symbol visibility in `perf script`. Important symbols are explicitly non-inlined `leaf` and `parent`, plus signal-driven termination via `done`; risk is low, but semantics depend on the compiler respecting the external `noinline` annotation.

## `sources/bpf-next/tools/perf/tests/workloads/noploop.c`
Purpose: simplest busy-loop workload, mainly to keep a named thread alive with almost no useful work. Important symbols are `done`, `sighandler`, `pthread_setname_np`, and `noploop`; integration role is a stable target for perf collection where instruction mix should stay trivial. Risk is CPU-burning spin behavior by design.

## `sources/bpf-next/tools/perf/tests/workloads/sqrtloop.c`
Purpose: floating-point/math workload that repeatedly calls `sqrt(rand())` in a child process for a bounded time. Important symbols are `__sqrtloop`, `sqrtloop`, `done`, and the `fork`/`wait` structure; dependencies include `libm`, signals, and process control. Study note: because the actual loop runs in the child, tests using this workload must account for process-tree behavior rather than a single-threaded in-process loop.

## `sources/bpf-next/tools/perf/tests/workloads/thloop.c`
Purpose: multithreaded spin workload for report/aggregation tests, ensuring `test_loop` appears across multiple threads. Important symbols are `test_loop`, `thfunc`, `thloop`, `done`, runtime validation of `sec`/`nt`, and dynamic `pthread_t` allocation. Risk/study notes: error paths explicitly flip `done` so partially created threads terminate; busy-wait behavior is intentional.

## `sources/bpf-next/tools/perf/tests/workloads/traploop.c`
Purpose: architecture-specific trap workload; on `aarch64` it repeatedly executes `mrs ID_AA64ISAR0_EL1`, producing trap/eret activity, while other arches get a no-op stub. Important symbols are `trap_bench`, `BENCH_RUNS`, and `traploop`; study note: cross-arch behavior diverges sharply, so non-`aarch64` runs only validate workload plumbing.

## `sources/bpf-next/tools/perf/tests/wp.c`
Purpose: watchpoint test suite covering read-only, write-only, read/write, and attribute-modification hardware breakpoints through `perf_event_open`. Important symbols are `WP_TEST_ASSERT_VAL`, `get__perf_event_attr`, `__event`, four `test__wp_*` cases, and `suite__wp`; dependencies include `perf_event_attr`, `PERF_EVENT_IOC_MODIFY_ATTRIBUTES`, arch conditionals, and direct `read`/`ioctl` syscalls. Risk/study notes: results are hardware- and kernel-support-dependent, many cases skip by architecture or `-ENODEV`, and the modify test mutates subtest skip reasons dynamically on `ENOTTY`.

## `sources/bpf-next/tools/perf/trace/beauty/arch/x86/include/asm/irq_vectors.h`
Purpose: vendored x86 IRQ-vector layout header used as source material for trace beautifiers and related generated tables. Important content is the macro taxonomy (`FIRST_EXTERNAL_VECTOR`, `FIRST_SYSTEM_VECTOR`, APIC vectors, `NR_IRQS` sizing logic) and heavy compile-time dependence on config macros like `CONFIG_X86_LOCAL_APIC`, `CONFIG_X86_IO_APIC`, and `CONFIG_PCI_MSI`. Study note: this is ABI/config-definition input, not executable code; generated consumers must tolerate config-gated omissions.

## `sources/bpf-next/tools/perf/trace/beauty/arch/x86/include/uapi/asm/prctl.h`
Purpose: x86 `arch_prctl` constant definitions used to stringify syscall arguments. Important symbols are the `ARCH_*` request codes plus shadow-stack and xcomp-related constants; integration role is as canonical numeric input for generated lookup arrays. Risk is kernel drift: new `ARCH_*` codes require regenerating or extending perf’s beautifier tables.

## `sources/bpf-next/tools/perf/trace/beauty/arch_errno_names.c`
Purpose: thin compilation unit that just includes a generated errno-name array implementation. Integration role is to bind `trace/beauty/generated/arch_errno_name_array.c` into the build; study note: all real logic lives in generated output and the companion generator script.

## `sources/bpf-next/tools/perf/trace/beauty/arch_errno_names.sh`
Purpose: code generator that preprocesses per-arch `errno.h` headers and emits C lookup functions plus an arch-selector function. Important functions are `arch_string`, `asm_errno_file`, `create_errno_lookup_func`, `process_arch`, and `create_arch_errno_table_func`; dependencies are `gcc -E -dM`, `grep`, `awk`, `sort`, and the tools include tree. Risk/study notes: parsing relies on macro shape and shell pipelines, arch matching normalizes names to lowercase/underscore form, and the fallback path is `asm-generic/errno.h`.

## `sources/bpf-next/tools/perf/trace/beauty/arch_prctl.c`
Purpose: runtime formatter for x86 `arch_prctl` request codes. Important symbols are the included generated arrays, three `DEFINE_STRARRAY_OFFSET` instances grouped into `x86_arch_prctl_codes`, `x86_arch_prctl__scnprintf_code`, and exported `syscall_arg__scnprintf_x86_arch_prctl_code`; integration role is `perf trace` syscall pretty-printing. Study note: the multiple arrays imply sparse/non-contiguous code ranges handled through the `strarrays` abstraction from `beauty.h`.

## `sources/bpf-next/tools/perf/trace/beauty/beauty.h`
Purpose: central interface for syscall-argument beautification, defining string-array helpers, the `syscall_arg`/`augmented_arg` data model, and the exported formatter/parser function prototypes. Important symbols are `struct strarray`, `struct strarrays`, `DEFINE_STRARRAY*` macros, `struct syscall_arg`, mask/show-prefix semantics, and many `SCA_*`/`STUL_*` aliases. Integration role: shared contract across all `trace/beauty/*.c` formatters and augmented-argument decoding paths; risk/study note is that `arg->mask`, `arg->augmented`, and `show_string_prefix` are stateful cross-formatter mechanisms, so individual formatters can affect later argument rendering.

## `sources/bpf-next/tools/perf/trace/beauty/clone.c`
Purpose: formats `clone(2)` flags and adjusts argument masking/return formatting based on selected clone features. Important symbols are local `clone__scnprintf_flags`, generated `clone_flags_array.c`, and `syscall_arg__scnprintf_clone_flags`; dependencies include `sched.h` clone constants and `arg->mask` semantics from `beauty.h`. Study note: this formatter is not purely presentational, because it hides unused clone arguments (`parent_tidptr`, `child_tidptr`, `tls`) according to the flag bits.

## `sources/bpf-next/tools/perf/trace/beauty/clone.sh`
Purpose: generator for the `clone_flags[]` string table by scraping `sched.h`. It depends on a specific `#define CLONE_* 0x...` regex and uses `ilog2(value)+1` indexing, so the emitted table assumes single-bit flag constants and will not represent composite values directly.

## `sources/bpf-next/tools/perf/trace/beauty/drm_ioctl.sh`
Purpose: emits a static table mapping DRM ioctl command numbers to symbolic names, including core DRM and i915-specific commands. Dependencies are vendored DRM headers and regex/sed extraction of `DRM_IOCTL_*` and `DRM_I915_*`; risk is that it only knows the explicitly scraped headers, so other driver-private ioctl families are invisible unless the script is expanded.

## `sources/bpf-next/tools/perf/trace/beauty/eventfd.c`
Purpose: local formatter for `eventfd` flag arguments without relying on generated tables. Important symbols are fallback definitions for `EFD_*` constants and `syscall_arg__scnprintf_eventfd_flags`; integration role is lightweight syscall pretty-printing. Study note: zero is rendered as `"NONE"` and unknown leftover bits are preserved numerically, which makes the formatter resilient to forward-compatible flag additions.

## `sources/bpf-next/tools/perf/trace/beauty/fadvise.sh`
Purpose: generator for `POSIX_FADV_*` advice names. It scrapes `fadvise.h`, sorts by numeric value, and explicitly filters out s390-specific `DONTNEED`/`NOREUSE` oddities; the comments acknowledge this as a hack and a portability risk for cross-arch trace decoding.

## `sources/bpf-next/tools/perf/trace/beauty/fcntl.c`
Purpose: formats `fcntl` commands and, contextually, the third argument or syscall return value for command-specific semantics. Important symbols are `fcntl__scnprintf_getfd`, `fcntl__scnprintf_getlease`, `syscall_arg__scnprintf_fcntl_cmd`, and `syscall_arg__scnprintf_fcntl_arg`; dependencies include `linux/fcntl.h`, `open__scnprintf_flags`, and `syscall_arg__set_ret_scnprintf`. Study note: command decoding mutates both `arg->mask` and the return-value formatter, so this file is a good example of beautifiers encoding syscall semantics rather than just name lookup.

## `sources/bpf-next/tools/perf/trace/beauty/flock.c`
Purpose: formatter for `flock` operation flags, including less common `LOCK_MAND`, `LOCK_READ`, `LOCK_WRITE`, and `LOCK_RW`. Important symbols are fallback constant definitions and `syscall_arg__scnprintf_flock`; risk/study note: the parser consumes overlapping bits in a fixed order, so output order is deterministic but tied to the current command sequence.

## `sources/bpf-next/tools/perf/trace/beauty/fs_at_flags.c`
Purpose: pretty-printers for `AT_*` flag sets used by multiple *at syscalls, with a separate path for `faccessat2` because `AT_EACCESS` aliases `AT_REMOVEDIR`. Important symbols are generated `fs_at_flags_array.c`, `syscall_arg__scnprintf_fs_at_flags`, `faccessat2__scnprintf_flags`, and `syscall_arg__scnprintf_faccessat2_flags`; dependencies include `linux/fcntl.h` and a local compatibility define for `AT_EACCESS`. Study note: the alias handling explains why one shared string table is insufficient for all call sites.

## `sources/bpf-next/tools/perf/trace/beauty/fs_at_flags.sh`
Purpose: generator for the shared `AT_*` bitflag table. It intentionally excludes `AT_EACCESS`, `AT_STATX_SYNC_TYPE`, `AT_HANDLE_*`, and `AT_RENAME_NOREPLACE` because those are aliases, masks, or syscall-specific meanings; risk is that consumers must remember to special-case those exclusions elsewhere.

## `sources/bpf-next/tools/perf/trace/beauty/fsconfig.sh`
Purpose: simple generator for `FSCONFIG_*` command names from `mount.h`. It relies on enum-style assignment lines rather than preprocessor defines, making it narrower but straightforward for the current header layout.

## `sources/bpf-next/tools/perf/trace/beauty/fsmount.c`
Purpose: formatter for `fsmount`/mount attribute flags, including special treatment of the zero-valued `MOUNT_ATTR_RELATIME`. Important symbols are fallback `MOUNT_ATTR__ATIME` and `MOUNT_ATTR_RELATIME`, generated `fsmount_arrays.c`, `fsmount__scnprintf_attr_flags`, and `syscall_arg__scnprintf_fsmount_attr_flags`; dependencies include `sys/mount.h`. Study note: the code deliberately skips direct table formatting for pure atime-mode zero values, then appends `"RELATIME"` manually.

## `sources/bpf-next/tools/perf/trace/beauty/fsmount.sh`
Purpose: generator for `MOUNT_ATTR_*` flag names. It excludes `MOUNT_ATTR_RELATIME` and allows only names beginning with a capital/number after the prefix so that internal mask macros like `MOUNT_ATTR__ATIME` are handled manually in the C formatter.

## `sources/bpf-next/tools/perf/trace/beauty/fspick.c`
Purpose: formatter for `fspick` flags using a generated string table. Important symbols are local `fspick__scnprintf_flags`, included `fspick_arrays.c`, and exported `syscall_arg__scnprintf_fspick_flags`; integration role is standard `perf trace` flag printing with no extra masking semantics.

## `sources/bpf-next/tools/perf/trace/beauty/fspick.sh`
Purpose: generator for `FSPICK_*` flag names from `mount.h`. It uses the common grep/sed/xargs/`ilog2` pattern, so it assumes power-of-two flag definitions and header formatting stability.

## `sources/bpf-next/tools/perf/trace/beauty/futex_op.c`
Purpose: formatter for the futex operation word and a semantic controller for which futex arguments are meaningful for each op. Important symbols are fallback futex constants, `syscall_arg__scnprintf_futex_op`, local `enum syscall_futex_args`, and handling of `FUTEX_PRIVATE_FLAG`/`FUTEX_CLOCK_REALTIME`; dependencies include `<linux/futex.h>`. Study note: like `fcntl.c`, this file is semantically important because it masks unrelated syscall arguments depending on the decoded command.

## `sources/bpf-next/tools/perf/trace/beauty/futex_val3.c`
Purpose: formatter for the futex `val3` argument, primarily distinguishing `FUTEX_BITSET_MATCH_ANY` from arbitrary bitsets. Important symbol is `syscall_arg__scnprintf_futex_val3`; risk/study note: the fallback numeric formatting string is `"%#xd"`, which looks unusual and is worth checking if formatting behavior around non-`MATCH_ANY` values ever seems off.

## `sources/bpf-next/tools/perf/trace/beauty/include/linux/socket.h`
Purpose: vendored kernel socket header used as local source of ABI constants, structs, and helper macros for trace beautifiers and generators. Important content includes `sockaddr` variants, `msghdr`/`cmsghdr`, address-family and socket-level constants (`AF_*`, `PF_*`, `SOL_*`, `MSG_*`), and many syscall helper prototypes; integration role is header input, not direct runtime logic. Risk/study notes: this is large ABI surface area copied into perf, so header drift versus the running kernel can affect decoding completeness.

## `sources/bpf-next/tools/perf/trace/beauty/include/uapi/drm/drm.h`
Purpose: vendored DRM UAPI header providing ioctl numbers, enums, structs, capabilities, and event definitions used by DRM-related beautifier generation. Important content for this subset is `DRM_COMMAND_BASE`, the many `DRM_IOCTL_*` definitions, and device/generic ioctl numbering boundaries that `drm_ioctl.sh` scrapes. Risk/study notes: it is a high-churn UAPI header with substantial ABI surface, so generated ioctl-name coverage depends on periodically resyncing this copy and any companion driver headers such as `i915_drm.h`.
