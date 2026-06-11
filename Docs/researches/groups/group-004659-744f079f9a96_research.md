## `sources/bpf-next/tools/testing/selftests/pidfd/pidfd_poll_test.c`
Purpose: stress pidfd death-notification readiness by repeatedly forking a child, opening its pidfd, killing it, and waiting for `poll(POLLIN)`. Important pieces are the global `timeout` set from `SIGALRM`, optional iteration count from argv, and the `sys_pidfd_open` / `sys_pidfd_send_signal` wrappers from `pidfd.h`. Integration is a plain kselftest (`kselftest.h`) regression for pidfd poll semantics; risks are signal-state leakage (`timeout` is never reset inside the loop), heavy process churn, and sensitivity to transient `fork()` `EAGAIN`.

## `sources/bpf-next/tools/testing/selftests/pidfd/pidfd_setattr_test.c`
Purpose: verify pidfs objects reject normal file-metadata mutation and execution. The fixture creates a child in new user/pid namespaces, then tests `fchown`, `fchmod`, and `execveat(..., AT_EMPTY_PATH)` against the pidfd, expecting `EOPNOTSUPP` or `EACCES`. Depends on `pidfd.h` helpers such as `create_child()` and the kselftest harness macros; the main study point is that pidfds are intentionally non-regular file descriptors with limited VFS behavior.

## `sources/bpf-next/tools/testing/selftests/pidfd/pidfd_setns_test.c`
Purpose: exhaustively test `setns()` with pidfds, namespace FDs from `/proc/.../ns/*`, and pidfd-derived namespace FDs returned via pidfd ioctls. Key structures are `ns_info[]`, the `current_nsset` fixture with three child scenarios, and helper routines `switch_timens()`, `preserve_ns()`, and `in_same_namespace()`. Integration-wise this is a broad namespace-attachment conformance test for pidfd-based APIs; risks are heavy dependence on kernel namespace support, privileges, timing, and special handling of PID namespaces where the caller’s current namespace view is compared differently.

## `sources/bpf-next/tools/testing/selftests/pidfd/pidfd_test.c`
Purpose: cover pidfd signaling and readiness semantics, including self-signaling, signaling exited or recycled PIDs, and polling behavior around thread-group leader exit and exec in non-leader threads. Important symbols include `pidfd_clone()`, `send_signal()`, `have_pidfd_send_signal`, `PIDFD_MAX_DEFAULT`, and the epoll-based `poll_pidfd()`. It integrates with `pidfd.h` wrappers and `kselftest.h`; study notes are that several tests are timing-sensitive, namespace-sensitive, and intentionally probe pid reuse edge cases rather than only the happy path.

## `sources/bpf-next/tools/testing/selftests/pidfd/pidfd_wait.c`
Purpose: validate `waitid(P_PIDFD, ...)` on pidfds for normal exit, stop/continue/kill state transitions, and nonblocking pidfds. Important symbols are `ptr_to_u64()`, `__clone_args` with `CLONE_PIDFD`, and the nonblocking `PIDFD_NONBLOCK` cases that distinguish `ECHILD`, `EAGAIN`, and `WNOHANG` behavior. Integration is via `kselftest_harness.h` and `pidfd.h`; a notable risk is kernel-version variance, which is handled by skipping when `pidfd_open()` rejects `PIDFD_NONBLOCK`.

## `sources/bpf-next/tools/testing/selftests/pidfd/pidfd_xattr_test.c`
Purpose: verify pidfs extended attributes can be set, listed, fetched, removed, and reopened persistently via a fresh pidfd. The fixture creates a child in new user/pid namespaces; tests exercise `fsetxattr`, `fgetxattr`, `flistxattr`, and `fremovexattr`, including a reopen-after-close persistence check. Integration depends on pidfd support for xattrs plus `sys_pidfd_open`; study risk is that this test assumes trusted xattrs are permitted in the environment and contains a syntactic oddity in one `ASSERT_EQ(..., 0)` line that would matter during compilation review.

## `sources/bpf-next/tools/testing/selftests/power_supply/Makefile`
Purpose: declare the power-supply selftest payload. `TEST_PROGS := test_power_supply_properties.sh` and `TEST_FILES := helpers.sh` hand execution and file packaging to the common `../lib.mk` rules. Integration is minimal but important: only the shell entrypoint is a runnable test, while helpers are staged alongside it.

## `sources/bpf-next/tools/testing/selftests/power_supply/helpers.sh`
Purpose: provide reusable KTAP-oriented shell helpers for validating power-supply sysfs properties and `uevent` contents. Important functions are `test_sysfs_prop*`, `_check_sysfs_prop_available`, `to_human_readable_unit`, `dump_file`, and `__test_uevent_prop`; dependencies are the KTAP helper functions sourced from `ktap_helpers.sh` and the global `DEVNAME`. Risks/study notes: numeric validation is shell/`awk` based, values are read directly from sysfs without trimming, and optional-property helpers intentionally convert missing files into skips rather than failures.

## `sources/bpf-next/tools/testing/selftests/power_supply/test_power_supply_properties.sh`
Purpose: enumerate one or more devices under `/sys/class/power_supply` and validate a fixed matrix of sysfs/uevent properties. Important configuration is `NUM_TESTS=33`, the optional single-device CLI override, and the per-property checks for ranges, enums, and units. Integration relies on `helpers.sh` plus KTAP output; the main maintenance risk is that plan counting must stay synchronized with the actual test list, and hardware diversity means many checks are intentionally optional rather than strict ABI guarantees.

## `sources/bpf-next/tools/testing/selftests/powerpc/Makefile`
Purpose: top-level dispatcher for PowerPC selftests. It normalizes `ARCH` to `powerpc`, defines `SUB_DIRS` only for PowerPC builds, and forwards `all`, `run_tests`, `install`, `emit_tests`, and `clean` into each subdirectory with per-target `OUTPUT` paths. Integration depends on `../lib.mk` and `flags.mk`; the important study point is that this tree is largely architecture-gated and orchestrated as many independent sub-suites.

## `sources/bpf-next/tools/testing/selftests/powerpc/alignment/Makefile`
Purpose: build the alignment-handler selftests `copy_first_unaligned` and `alignment_handler`. It includes shared build rules and explicitly adds `../harness.c` and `../utils.c` as prerequisites. Integration role is simple: this directory is a small two-binary suite layered on the common powerpc harness.

## `sources/bpf-next/tools/testing/selftests/powerpc/alignment/alignment_handler.c`
Purpose: compare native versus emulated behavior of alignment-faulted loads/stores against cache-inhibited memory mappings. Key machinery is the signal-based fault skipper `sighandler()`, the macro-generated test families (`TEST`, `TESTP`, `LOAD_*`, `STORE_*`), the `do_test()` copy/compare loop, and HWCAP-gated suites for VSX/VMX/integer/FP/prefix instructions. Dependencies are `utils.h`, `instructions.h`, cache-inhibited memory from `/dev/fb0` or a user-supplied mapping, and Power-specific ucontext layout; risks are hardware specificity, dependence on working CI memory mappings, and intentionally broad inline-assembly surface area.

## `sources/bpf-next/tools/testing/selftests/powerpc/alignment/copy_first_unaligned.c`
Purpose: verify that `copy_first` faults with `SIGBUS` when the target is not 128-byte aligned. Important symbols are `expected_instruction`, `instruction_mask`, the SIGBUS handler that inspects the faulting PC, and the cacheline-aligned test buffer offset by `+1`. Integration depends on `instructions.h` exposing the raw `copy_first` instruction and on the common harness; the key study point is instruction-level validation via masked opcode matching rather than just “did a signal happen”.

## `sources/bpf-next/tools/testing/selftests/powerpc/benchmarks/Makefile`
Purpose: build several microbenchmarks plus a no-startup `exec_target`. Important configuration is `CFLAGS += -O2`, per-target `LDLIBS` for pthread usage, Altivec/VSX ABI flags for `context_switch`, and `-nostartfiles` for `exec_target`. Integration is with the shared harness for normal binaries, while `exec_target` is a bare helper binary used only by the fork benchmark.

## `sources/bpf-next/tools/testing/selftests/powerpc/benchmarks/context_switch.c`
Purpose: benchmark context-switch rates using pipe ping-pong, `sched_yield()`, or a userspace futex mutex, with threads or processes pinned to CPUs. Important symbols are the `actions` vtable, `touch()` feature toggles (`vdso`, FP, Altivec, vector), signal-driven per-second reporting, and the small futex mutex built on `__atomic_*` plus `SYS_futex`. Integration is standalone benchmarking with `utils.h` for CPU selection/HWCAP checks; risks are dependence on scheduling behavior, process-group-wide termination via `kill(0, SIGUSR1)`, and possible benchmark distortion from the optional register-touch work.

## `sources/bpf-next/tools/testing/selftests/powerpc/benchmarks/exec_target.c`
Purpose: provide a minimal exec target for the fork benchmark that exits via a raw `SYS_exit` system call. The only real symbol is `_start`, written in inline asm with explicit clobbers and no libc startup. Integration role is binary-tooling focused: it isolates exec cost from userspace runtime initialization.

## `sources/bpf-next/tools/testing/selftests/powerpc/benchmarks/fork.c`
Purpose: benchmark thread creation, `fork()`, `vfork()`, and optional `execve("./exec_target")` loops. Important configuration is the CLI flags `--fork`, `--vfork`, `--exec`, `--timeout`, plus CPU affinity control and per-second signal-based reporting. Integration uses the local `exec_target` helper when requested; study notes are that `vfork()` plus optional exec is intentionally delicate, and the code changes CWD to the binary directory so `./exec_target` resolves predictably.

## `sources/bpf-next/tools/testing/selftests/powerpc/benchmarks/futex_bench.c`
Purpose: time a huge number of `FUTEX_WAKE` syscalls on a dummy address. Important pieces are the `futex()` macro bound to `__NR_futex`, `ITERATIONS`, and the long timeout override. Integration is a simple harnessed benchmark; risk is that it measures syscall overhead more than synchronization semantics because the wake never contends.

## `sources/bpf-next/tools/testing/selftests/powerpc/benchmarks/gettimeofday.c`
Purpose: measure bulk `gettimeofday()` cost over 100,000,000 calls. The logic is intentionally small: record start/end times and print elapsed seconds. Integration is only through the harness; the main study note is that the benchmark includes VDSO/libc behavior rather than just kernel entry cost.

## `sources/bpf-next/tools/testing/selftests/powerpc/benchmarks/mmap_bench.c`
Purpose: benchmark repeated anonymous `mmap`/`munmap` with optional page-fault touching across a 128 MiB region. Important configuration is `ITERATIONS`, `MEMSIZE`, `PAGE_SIZE`, `CHUNK_COUNT`, and CLI `--pgfault` / `--iterations`. Integration is straightforward harness usage; risks are memory-pressure sensitivity and hardcoded 64 KiB page stepping, which is clearly Power-oriented.

## `sources/bpf-next/tools/testing/selftests/powerpc/benchmarks/null_syscall.c`
Purpose: measure per-syscall nanoseconds/cycles for repeated `gettid` calls. Important symbols are `mftb()`, dynamic frequency estimation from `/proc/cpuinfo`, `cpu_soak_usecs()` to raise CPU frequency, and reporting that converts timebase ticks to cycles. Integration is standalone; risks are frequency-detection heuristics, dependence on dynamic `/proc/cpuinfo`, and a stray `#define TIME(A, STR)` that appears unused/incomplete.

## `sources/bpf-next/tools/testing/selftests/powerpc/cache_shape/Makefile`
Purpose: build the single `cache_shape` binary with shared powerpc flags and helpers. It depends on `../harness.c` and `../utils.c`. Integration is just a one-test subdirectory.

## `sources/bpf-next/tools/testing/selftests/powerpc/cache_shape/cache_shape.c`
Purpose: read auxv cache-shape entries and require either a complete set or none at all. Important pieces are the fallback `AT_L*_*` constants, `print_size()`, `print_geo()`, and the `found` accounting in `test_cache_shape()`. Integration depends on `utils.h` auxv helpers; study notes are that this is an ABI/introspection test rather than a performance test, and it treats partial auxv exposure as failure.

## `sources/bpf-next/tools/testing/selftests/powerpc/copyloops/Makefile`
Purpose: build many selftest variants for PowerPC copy/memcpy/memmove assembly loops. Important configuration is 64-bit-only compilation, Power4/Altivec flags, generated per-case `SELFTEST_CASE` macros, VMX-specific variants, and special exception-validation binaries using alternate sources/stubs. Integration is tightly coupled to the assembly files and validation C harnesses; risks are substantial ABI sensitivity and dependence on custom local header shims.

## `sources/bpf-next/tools/testing/selftests/powerpc/copyloops/asm/asm-compat.h`
Purpose: placeholder include to satisfy kernel assembly source dependencies in selftests. It contains no compatibility definitions. Study note: if upstream assembly starts relying on real contents from this header, these tests will stop being self-contained.

## `sources/bpf-next/tools/testing/selftests/powerpc/copyloops/asm/feature-fixups.h`
Purpose: empty stub for kernel `feature-fixups` includes. Integration is purely to make copied kernel assembly assemble in userspace. Risk is the same as other empty stubs: divergence from kernel expectations.

## `sources/bpf-next/tools/testing/selftests/powerpc/copyloops/asm/kasan.h`
Purpose: empty KASAN header shim for the copyloop assembly builds. It lets sources include kernel headers without pulling real KASAN logic. Study note: symbol/behavior assumptions must instead be handled by local macros elsewhere.

## `sources/bpf-next/tools/testing/selftests/powerpc/copyloops/asm/ppc_asm.h`
Purpose: userspace wrapper around `<ppc-asm.h>` that defines the subset of kernel assembly macros these tests need. Important items are stack-layout macros, `_GLOBAL*` symbol adapters, exception-table emission via `EX_TABLE`, feature-section shims, and `DCBT_SETUP_STREAMS`. Integration role is central for assembling copied kernel string routines; risk is semantic drift from real kernel macro behavior, especially around alternative instruction sections.

## `sources/bpf-next/tools/testing/selftests/powerpc/copyloops/asm/processor.h`
Purpose: empty shim for kernel `processor.h`. It exists only to satisfy copied assembly includes. Risk is latent breakage if the assembly starts expecting actual register or feature definitions from this header.

## `sources/bpf-next/tools/testing/selftests/powerpc/copyloops/copy_mc_64.S`
Purpose: selftest copy-machine-check routine adapted from kernel copy code, with exception tables that return uncopied length on faults. Important symbols are `copy_mc_generic`, the `err1/err2/err3` exception-table macros, stack save/restore of nonvolatile registers, and the block-copy structure that aligns then copies 128B/64B/32B/16B tails. Integration is via `validate.c`-style harnesses and local `EXPORT_SYMBOL_GPL` stubs; study notes are fault-fixup correctness and precise remaining-byte accounting.

## `sources/bpf-next/tools/testing/selftests/powerpc/copyloops/copy_tofrom_user_reference.S`
Purpose: provide a simple byte-wise reference implementation with exception-table fixups for validating faulting copy routines. It exposes `copy_tofrom_user_reference` and returns remaining bytes using `ctr`. Integration is with `exc_validate.c` as the oracle for expected behavior; the important point is that correctness beats performance here.

## `sources/bpf-next/tools/testing/selftests/powerpc/copyloops/copyuser_64.S`
Purpose: userspace build of the kernel’s generic 64-bit `__copy_tofrom_user` path, including fast aligned copies, unaligned cases, page-sized special handling, and elaborate fault fixups. Important symbols/macros are `SELFTEST_CASE`, `lex`/`stex`, `.Lld_exc` / `.Lst_exc`, `.Lcopy_page_4K`, and the copied feature-section logic that toggles behavior for CPU cases like POWER6. Integration is core to the copyloop validation suite; risks are high because exception-table offsets, saved original arguments, and r3-offset arithmetic all must stay perfectly in sync.

## `sources/bpf-next/tools/testing/selftests/powerpc/copyloops/copyuser_power7.S`
Purpose: POWER7-specialized copy-to/from-user implementation with both non-VMX and VMX fast paths. Important pieces are exception-table error ladders, stream prefetch setup, aligned versus permuting VMX copy loops, and the fallback to `__copy_tofrom_user_base` on some faults. Integration depends on `stubs.S`, `ppc_asm.h`, and validation C code; study notes are that this file mixes kernel-like exception recovery with vector-state assumptions, making it the trickiest path in the suite.

## `sources/bpf-next/tools/testing/selftests/powerpc/copyloops/exc_validate.c`
Purpose: validate copy-loop exception handling by trapping SIGSEGV, consulting the linked `__ex_table`, and redirecting the faulting PC to the assembly fixup target. Important symbols are `__start___ex_table`, `__stop___ex_table`, `UCONTEXT_NIA`, `COPY_LOOP`, and the comparison against `test_copy_tofrom_user_reference()`. Integration role is critical for fault-path verification; risks are architecture-specific ucontext manipulation and reliance on linker-provided exception-table section boundaries.

## `sources/bpf-next/tools/testing/selftests/powerpc/copyloops/linux/export.h`
Purpose: stub out kernel export macros so copied kernel assembly links in userspace. It defines `EXPORT_SYMBOL`, `EXPORT_SYMBOL_GPL`, and `EXPORT_SYMBOL_KASAN` as no-ops. Integration is purely build-enabling.

## `sources/bpf-next/tools/testing/selftests/powerpc/copyloops/mem_64.S`
Purpose: userspace copy of PowerPC `memset`/`memmove`-related assembly routines, including backward-copy logic. Important symbols are `memset`, `__memset16/32/64`, `memmove`, and `backwards_memcpy`, with stack macros from the local asm headers. Integration is through `memmove_validate.c` and stubbed symbol names; study notes are overlap handling and ABI-preserving stack/register usage rather than exception recovery.

## `sources/bpf-next/tools/testing/selftests/powerpc/copyloops/memcpy_64.S`
Purpose: generic PowerPC `memcpy` assembly, including little-endian fallback and big-endian optimized paths derived from kernel code. Important configuration is `SELFTEST_CASE`, feature sections around VMX-copy substitution, and the aligned/unaligned/tail copy ladders. Integration is with `validate.c` and `memcpy_stubs.S`; risk comes from copied kernel optimization logic plus endianness-specific control flow.

## `sources/bpf-next/tools/testing/selftests/powerpc/copyloops/memcpy_power7.S`
Purpose: POWER7-specific `memcpy` with optional VMX acceleration for larger copies. Important symbols are `memcpy_power7`, the VMX versus non-VMX branch controlled by `SELFTEST_CASE`, stream prefetch setup, and tail-call exits through `exit_vmx_ops`. Integration is with the benchmark/validation harness and local VMX entry/exit stubs; study notes are the large-copy thresholding and the separate relatively-aligned versus permute-based VMX loops.

## `sources/bpf-next/tools/testing/selftests/powerpc/copyloops/memcpy_stubs.S`
Purpose: rename the tested routines to the validation harness’ expected symbol names. It maps `memcpy` to `test_memcpy` and `backwards_memcpy` to `test_backwards_memcpy` using unconditional branches. Integration is binary glue only.

## `sources/bpf-next/tools/testing/selftests/powerpc/copyloops/memmove_validate.c`
Purpose: compare the test `memmove` implementation against libc `memmove` across many overlap patterns. Important pieces are `BUF_LEN`, `MAX_OFFSET`, the triple loop over source/destination/length, and `TEST_MEMMOVE`. Integration is as a correctness harness; risk is brute-force runtime cost rather than logic complexity.

## `sources/bpf-next/tools/testing/selftests/powerpc/copyloops/stubs.S`
Purpose: provide minimal implementations of helper symbols expected by copied kernel assembly in selftests. `enter_vmx_ops` always reports success, `exit_vmx_ops` is a no-op, and `__copy_tofrom_user_base` simply returns. Integration note: these stubs intentionally model only enough environment for validation, so they are not behavioral substitutes for kernel runtime.

## `sources/bpf-next/tools/testing/selftests/powerpc/copyloops/validate.c`
Purpose: stress-test copy routines for correctness, redzone preservation, and return-value conventions over many lengths and alignments. Important symbols are `COPY_LOOP`, `BUFLEN`, `POISON`, `VMX_COPY_THRESHOLD` for VMX builds, and `do_one()` which checks copied bytes and untouched guard regions. Integration is the main non-fault correctness harness for the copyloop assembly family; risk is that it accepts either `0` or destination-pointer returns, matching the mixed conventions of the copied routines.

## `sources/bpf-next/tools/testing/selftests/powerpc/dexcr/Makefile`
Purpose: build DEXCR tests plus helper utilities `lsdexcr` and `chdexcr`. Important configuration is `CFLAGS += $(KHDR_INCLUDES)` and non-PIE/no-ROP-protect flags for `hashchk_test`, which likely matter for low-level instruction and signal behavior. Integration uses common harness/utils plus shared `dexcr.c`.

## `sources/bpf-next/tools/testing/selftests/powerpc/dexcr/chdexcr.c`
Purpose: CLI wrapper that sets DEXCR on-exec prctl bits before `execvp()` of a target program. Important pieces are option parsing by string prefix, the `aspects[]` table from `dexcr.h`, and `pr_set_dexcr()` calls with `PR_PPC_DEXCR_CTRL_SET_ONEXEC` or `CLEAR_ONEXEC`. Integration role is tool-like rather than a test binary; study notes are that unsupported aspects are filtered by `prctl == -1` and unknown options are fatal.

## `sources/bpf-next/tools/testing/selftests/powerpc/dexcr/dexcr.c`
Purpose: shared low-level DEXCR helpers for presence detection, prctl wrappers, hash instruction helpers, and child-process waiting. Important symbols are `dexcr_exists()`, `pr_get_dexcr()`, `pr_set_dexcr()`, `hashst()`, `hashchk()`, `do_bad_hashchk()`, and `get_dexcr()` reading DEXCR/HDEXCR SPRs. Integration spans all DEXCR binaries; risks are architecture-specific signal/probe behavior and direct inline-assembly use of privileged-looking facilities exposed via userspace-visible SPRs.

## `sources/bpf-next/tools/testing/selftests/powerpc/dexcr/dexcr.h`
Purpose: shared DEXCR metadata and prototypes. Important content is the `DEXCR_PR_BIT()` mapping, the `dexcr_aspect` table describing user-visible aspects and prctl selectors, raw hash instruction encoders, and the `enum dexcr_source`. Integration-wise this is the contract between tests/tools and the helper implementation; study note: `PHIE` is documented but deliberately not prctl-configurable (`prctl = -1`).

## `sources/bpf-next/tools/testing/selftests/powerpc/dexcr/dexcr_test.c`
Purpose: exercise prctl-based DEXCR editing, including set/clear, on-exec inheritance, invalid combinations, and fork/exec propagation. Important functions are `dexcr_prctl_aspect_test()` and `dexcr_prctl_onexec_test_child()`, with per-aspect wrappers for IBRTPD, SRAPD, and NPHIE. Integration relies on `dexcr.c` and self-reexec through `/proc/self/exe`; risk is that failures can come from either kernel prctl semantics or hardware feature availability, so the early skip gating matters.

## `sources/bpf-next/tools/testing/selftests/powerpc/dexcr/hashchk_test.c`
Purpose: validate hash instruction behavior under DEXCR[NPHIE], including signal delivery, key randomization across exec, and key sharing across fork/clone. Important pieces are `require_nphie()`, `hashchk_handler`, `fill_hash_values()`, `count_hash_values_matches()`, and the self-reexec child used to export hash outputs via a pipe. Integration depends on `dexcr.c` hash helpers and raw signal behavior; study notes are that this is both an instruction test and a process-key-lifecycle test.

## `sources/bpf-next/tools/testing/selftests/powerpc/dexcr/lsdexcr.c`
Purpose: introspection tool that prints current DEXCR/HDEXCR/effective bits and explains per-aspect configuration sources. Important functions are `print_dexcr()`, `print_aspect()`, and `print_aspect_config()`, which correlate live SPR state with prctl state and hypervisor-enforced bits. Integration is diagnostic rather than assertive; risk is acknowledged non-atomicity between reading DEXCR, HDEXCR, and prctl state.

## `sources/bpf-next/tools/testing/selftests/powerpc/dscr/Makefile`
Purpose: build the DSCR selftest suite. Important configuration is linking pthread for the tests that use threads and pulling shared `../harness.c` and `../utils.c`. Integration is a conventional sub-suite build file.

## `sources/bpf-next/tools/testing/selftests/powerpc/dscr/dscr.h`
Purpose: DSCR-specific helper header exposing SPR accessors and sysfs default accessors. Important symbols are `get_dscr()`, `set_dscr()`, `get_dscr_usr()`, `set_dscr_usr()`, `get_default_dscr()`, `set_default_dscr()`, constants like `DSCR_MAX`, `COUNT`, and sysfs paths, plus lightweight memory barriers. Integration spans all DSCR tests; study note is that helper functions call `exit(1)` on sysfs I/O failure, so they are test-oriented, not library-grade.

## `sources/bpf-next/tools/testing/selftests/powerpc/dscr/dscr_default_test.c`
Purpose: verify that changing the system-wide default DSCR via sysfs propagates immediately to threads. Important pieces are the lockstep writer/reader semaphore test and the multi-threaded random writer/readers coordinated via `pthread_rwlock` and barriers. Integration depends on DSCR sysfs plus direct SPR reads; risks are privilege requirements for sysfs writes and high concurrency assumptions.

## `sources/bpf-next/tools/testing/selftests/powerpc/dscr/dscr_explicit_test.c`
Purpose: verify explicit DSCR writes via privileged and user-state SPR numbers across threads and random interleavings. Important functions are `dscr_explicit_lockstep_test()` and `dscr_explicit_random_test()`, which repeatedly set DSCR via both `set_dscr()` and `set_dscr_usr()` and then read both views back. Integration is direct DSCR register testing; study notes are that the random test intentionally mixes yields to provoke scheduling interference.

## `sources/bpf-next/tools/testing/selftests/powerpc/dscr/dscr_inherit_exec_test.c`
Purpose: verify DSCR inheritance across `fork()` followed by `exec()`. Important pieces are `do_exec()` validating the inherited DSCR, the parent loop alternating between user and privileged setters, and reexec via `execlp(prog, prog, "exec", dscr_str, NULL)`. Integration depends on self-reexecution and DSCR helpers; risk is that the test skips only on missing DSCR support, not on sysfs default collision beyond an explicit `continue`.

## `sources/bpf-next/tools/testing/selftests/powerpc/dscr/dscr_inherit_test.c`
Purpose: verify DSCR inheritance across plain `fork()`. The parent iterates DSCR values, alternates setter paths, and the child immediately checks both privileged and user-visible reads. Integration is a simpler counterpart to the exec test; the main study point is that DSCR state is expected to be copied into the child process image.

## `sources/bpf-next/tools/testing/selftests/powerpc/dscr/dscr_sysfs_test.c`
Purpose: verify that writing the global DSCR default sysfs file updates all per-CPU DSCR sysfs files. Important helpers are `check_cpu_dscr_default()` and `check_all_cpu_dscr_defaults()`, which iterate `CPU_PATH` directories and compare each `cpu*/dscr` file against the system value. Integration is sysfs-facing only; risks are assumptions about directory naming and `d_type` reliability from `readdir()`.

## `sources/bpf-next/tools/testing/selftests/powerpc/dscr/dscr_sysfs_thread_test.c`
Purpose: verify that sysfs-written default DSCR values are visible to a thread when pinned across CPUs. Important pieces are `check_cpu_dscr_thread()`, which loops over `CPU_SETSIZE` affinity masks, and `test_thread_dscr()`, which compares both DSCR views to the expected value. Integration combines sysfs writes and runtime thread migration; risk is dependence on `sched_setaffinity()` behavior and sparse CPU IDs.

## `sources/bpf-next/tools/testing/selftests/powerpc/dscr/dscr_user_test.c`
Purpose: verify that writing DSCR via either kernel or user SPR interface is reflected identically through both read paths. The central helper is `check_dscr()`, and the test loops across `COUNT` values using `set_dscr()` and `set_dscr_usr()`. Integration is minimal and direct; the study note is that it checks equivalence of the two interfaces rather than system-wide propagation.

## `sources/bpf-next/tools/testing/selftests/powerpc/eeh/Makefile`
Purpose: package the EEH shell tests. It exposes `eeh-basic.sh` as a runnable test, ships helper scripts/settings, and includes shared powerpc flags and selftest library rules. The `noarg` target forwards to the parent makefile, which is a convenience entry.

## `sources/bpf-next/tools/testing/selftests/powerpc/eeh/eeh-basic.sh`
Purpose: enumerate breakable PCI devices, inject EEH errors one by one, and verify recovery plus stable `lspci` output. Important flow is `eeh_test_prep`, candidate enumeration with `eeh_can_break`, and per-device `eeh_one_dev` execution. Integration relies entirely on `eeh-functions.sh` and debugfs/sysfs interfaces; risks are destructive hardware interaction and environment dependence.

## `sources/bpf-next/tools/testing/selftests/powerpc/eeh/eeh-functions.sh`
Purpose: shared shell library for EEH capability checks, device filtering, error injection, recovery polling, and SR-IOV VF management. Important functions are `pe_ok`, `eeh_test_prep`, `eeh_can_break`, `eeh_one_dev`, `eeh_enable_vfs`, and `eeh_disable_vfs`, with `KSELFTESTS_SKIP=4` for skip signaling. Integration is strong with debugfs/sysfs and PCI topology; study notes are that this script intentionally mutates platform state and contains several hardware/driver-specific exclusions to avoid destabilizing the host.

## `sources/bpf-next/tools/testing/selftests/powerpc/eeh/eeh-vf-aware.sh`
Purpose: exercise EEH recovery on enabled SR-IOV VFs whose drivers support error recovery. It enables one VF per PF, filters via `eeh_can_recover`, injects failures with `eeh_one_dev`, and disables VFs afterward. Integration is layered fully on `eeh-functions.sh`; a visible risk is a likely logic bug at the end where it tests `$failed` even though only `tested`/`passed` are maintained.

## `sources/bpf-next/tools/testing/selftests/powerpc/eeh/eeh-vf-unaware.sh`
Purpose: exercise EEH recovery for VFs after unbinding drivers that do support recovery, to test the driver-unaware path. Important flow is VF enablement, optional driver unbind, error injection, and VF cleanup. Integration is again through `eeh-functions.sh`; risk is high because it actively unbinds drivers and depends on successful VF reprovisioning.

## `sources/bpf-next/tools/testing/selftests/powerpc/flags.mk`
Purpose: define common PowerPC selftest compiler flags and a build-time `GIT_VERSION` tag. Important configuration is `-std=gnu99 -O2 -Wall -Werror`, `-DGIT_VERSION=...`, and `-I$(selfdir)/powerpc/include`, all exported to sub-makes. Integration role is foundational: many tests rely on local include overrides and the git-version tag consumed by the harness.

## `sources/bpf-next/tools/testing/selftests/powerpc/harness.c`
Purpose: common fork-based harness for running each test in its own process group with timeout handling and Subunit-style reporting. Important symbols are `timeout`, `run_test()`, `test_harness_set_timeout()`, and `test_harness()` which maps `MAGIC_SKIP_RETURN_VALUE` to a skip result. Integration is broad across the powerpc tree; study notes are its SIGALRM/SIGINT-based kill-escalation model and deliberate post-wait `kill(-pid, SIGTERM)` cleanup of lingering helper threads/processes.

## `sources/bpf-next/tools/testing/selftests/powerpc/include/basic_asm.h`
Purpose: shared assembly convenience macros for stack frames, register-width abstraction, and immediate loading across 32/64-bit ABIs. Important content includes `PPC_LL/PPC_STL`, stack-frame layout macros for ELFv1/ELFv2, `PUSH_BASIC_STACK`/`POP_BASIC_STACK`, and `OP_REGS`. Integration is foundational for handwritten assembly tests; risk is that ABI assumptions are encoded in macros and must match the toolchain’s calling convention.

## `sources/bpf-next/tools/testing/selftests/powerpc/include/fpu_asm.h`
Purpose: macros and helper routine for saving/loading nonvolatile FPU registers in test assembly. Important pieces are `PUSH_FPU`, `POP_FPU`, and `load_fpu`. Integration is mainly in the math tests; study note is that the helper intentionally “clobbers” FPU state and should not be called from ordinary C code.

## `sources/bpf-next/tools/testing/selftests/powerpc/include/gpr_asm.h`
Purpose: macros and helper routine for saving/loading nonvolatile GPRs. Important content is `PUSH_NVREGS`, `POP_NVREGS`, the “below FPU” variants, and `load_gpr`. Integration is low-level assembly support for register-state tests and helpers.

## `sources/bpf-next/tools/testing/selftests/powerpc/include/instructions.h`
Purpose: central definition of raw Power ISA instruction encodings used by tests, notably `copy`, `paste`, and prefixed load/store forms. Important symbols are `COPY/PASTE` encoders, inline wrappers like `copy_first()`, opcode constants such as `PPC_INST_COPY_FIRST`, and the `PREFIX_MLS` / `PREFIX_8LS` macro families used by alignment tests. Integration spans alignment and instruction-feature tests; risk is that inline-asm string construction must match assembler expectations exactly.

## `sources/bpf-next/tools/testing/selftests/powerpc/include/pkeys.h`
Purpose: helper layer for PowerPC protection keys tests, including userspace AMR manipulation and raw syscalls. Important content is corrected `PKEY_*` constants, AMR helpers `pkeyreg_get/set`, syscall wrappers `sys_pkey_*`, `pkeys_unsupported()`, and the `siginfo_pkey()` compatibility accessor. Integration is with pkey-oriented tests not shown here; study note is that it works around libc drift and assumes Hash MMU support.

## `sources/bpf-next/tools/testing/selftests/powerpc/include/reg.h`
Purpose: low-level register and SPR definitions used across the powerpc selftests. Important symbols include `mfspr/mtspr`, DEXCR/DSCR/AMR/TM constants, vector raw encodings, and asm snippets for bulk GPR/FPR loads. Integration is very broad; this header is effectively the architecture-specific register contract for the whole subtree.

## `sources/bpf-next/tools/testing/selftests/powerpc/include/subunit.h`
Purpose: tiny output adapter emitting Subunit-like lines such as `test:`, `success:`, `failure:`, `skip:` and the git-version tag. Integration is direct from `harness.c`; study note is that reporting is intentionally minimal and string-based.

## `sources/bpf-next/tools/testing/selftests/powerpc/include/utils.h`
Purpose: shared utility API, feature probes, parse/file helpers, failure/skip macros, and signal-handler wrappers. Important content includes the `FAIL_IF*`/`SKIP_IF*` macro family, HWCAP helpers, auxiliary vector helpers, constants for POWER9/POWER10 feature bits, and the architecture-specific `UCONTEXT_*` accessors. Integration is nearly universal across the powerpc suite; risk is that many tests depend on its exact skip/fail semantics and on local implementations from unseen `utils.c`.

## `sources/bpf-next/tools/testing/selftests/powerpc/include/vmx_asm.h`
Purpose: VMX save/restore/load helper macros and a `load_vmx` routine for test assembly. It assumes 16-byte alignment and manipulates VMX nonvolatile registers `v20`-`v31`. Integration is used by vector-state preservation tests; study note is that it is intentionally intrusive and not general-purpose ABI glue.

## `sources/bpf-next/tools/testing/selftests/powerpc/include/vsx_asm.h`
Purpose: VSX load/store helpers for test code. Important routines are `load_vsx` and `store_vsx`, which move `vs20`-`vs31` using `lxvd2x/stxvd2x`. Integration is with VSX state tests and lower-level helpers; risk is dependence on VSX-capable toolchains and hardware.

## `sources/bpf-next/tools/testing/selftests/powerpc/lib/reg.S`
Purpose: actual assembly implementations for bulk register save/load helpers declared in `reg.h`. Important symbols are `load_gpr`, `store_gpr`, `store_fpr`, `loadvsx`, and `storevsx`, all using fixed layout buffers. Integration is shared library support for state-validation tests; study notes are the strict buffer layout contracts and large amount of handwritten register movement.

## `sources/bpf-next/tools/testing/selftests/powerpc/math/Makefile`
Purpose: build floating-point, VMX, VSX, and MMA state-preservation tests. Important configuration is common `-pthread -m64 -maltivec`, per-target extra sources, VSX flagging for `vsx_preempt`, and inclusion of `mma.S`. Integration is a compact math/state sub-suite under the common harness.

## `sources/bpf-next/tools/testing/selftests/powerpc/math/fpu.h`
Purpose: helper to fill FP arrays with varied pseudo-random values for register-state tests. The key symbol is `randomise_darray()`. Integration is small but useful: it avoids trivial constant patterns when checking state save/restore.

## `sources/bpf-next/tools/testing/selftests/powerpc/math/fpu_asm.S`
Purpose: assembly helpers for loading/checking FPU register state, testing preservation across `fork`, and spinning until preemption/signal tests stop. Important symbols are `check_fpu`, `check_all_fprs`, `test_fpu`, and `preempt_fpu`, along with the stack/FPU save macros. Integration is central to the FPU syscall/preempt/signal tests; risks are register-clobber assumptions and tight coupling to `mcontext`/calling-convention expectations.

## `sources/bpf-next/tools/testing/selftests/powerpc/math/fpu_denormal.c`
Purpose: verify a specific floating-point denormal-to-double conversion path on POWER8-class behavior. The test crafts a denormal `float`, converts it to `double`, and checks the exact bit pattern. Integration is tiny but hardware-sensitive; the main study note is that the failure mode discussed is kernel-side FP save/restore crashiness, so the test is intentionally narrow.

## `sources/bpf-next/tools/testing/selftests/powerpc/math/fpu_preempt.c`
Purpose: look for FPU register corruption across preemption by running many worker threads that continually verify their loaded FPR state. Important configuration is `PREEMPT_TIME`, `THREAD_FACTOR`, thread-local `darray`, and coordination via `threads_starting` and `running`. Integration depends on `preempt_fpu()` from assembly and the common harness; study note is that this is probabilistic, so a pass is weaker evidence than a failure.

## `sources/bpf-next/tools/testing/selftests/powerpc/math/fpu_signal.c`
Purpose: verify that signal-delivered FPU state in `ucontext_t` matches the thread’s live register contents. Important pieces are the `signal_fpu_sig()` handler that inspects `mc->fp_regs`, the worker loop built on `preempt_fpu()`, and repeated `pthread_kill(..., SIGUSR1)` rounds. Integration is with the same assembly worker used for preemption tests; risks are timing, signal-delivery races, and the deliberate omission of `f30/f31` because scratch use makes them unreliable here.

## `sources/bpf-next/tools/testing/selftests/powerpc/math/fpu_syscall.c`
Purpose: verify FPU state survives syscalls, especially `fork()`, under extra process churn. Important logic is `syscall_fpu()`, which invokes assembly `test_fpu()`, and `test_syscall_fpu()`, which forks helper processes to increase context switching. Integration depends on the assembly routine and common harness; study notes are that it treats both parent and child return paths as part of the validation and intentionally amplifies scheduler pressure.
