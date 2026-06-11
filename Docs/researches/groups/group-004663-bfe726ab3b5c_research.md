## `sources/bpf-next/tools/testing/selftests/proc/proc-empty-vm.c`
- Purpose: x86-only selftest for `/proc/$pid/{maps,numa_maps,smaps,smaps_rollup,statm}` when a trace-stopped child has effectively unmapped its entire userspace VM.
- Important symbols: `protection_key_support()` probes `pkey_alloc/pkey_free`; `vsyscall()` classifies the immutable vsyscall mapping into 3 modes and selects expected golden strings; `test_proc_pid_*()` functions validate exact procfs output.
- Dependencies/integration: uses `ptrace(PTRACE_TRACEME)`, `munmap()`, `/proc`, optional `CONFIG_NUMA` and `CONFIG_PROC_PAGE_MONITOR`, and x86 syscall numbers for pkeys. On unsupported arch it returns `4` (kselftest skip).
- Risks/study notes: timing is intentionally shaky (`sleep(1)` TODO notes lack of reliable completion signal); many checks are exact-string ABI assertions, so procfs formatting changes can break the test even if semantics stay correct.

## `sources/bpf-next/tools/testing/selftests/proc/proc-fsconfig-hidepid.c`
- Purpose: verifies procfs `hidepid` mount parameter accepts string forms through the fsopen/fsconfig API and rejects binary configuration.
- Important symbols: local wrappers `fsopen()` and `fsconfig()` call raw syscalls; `FSCONFIG_SET_BINARY` with key `"hidepid"` must fail `EINVAL`; string `"2"` and `"invisible"` must succeed.
- Dependencies/integration: depends on mount API syscalls from `linux/mount.h` / `linux/unistd.h`, and on procfs parameter parsing.
- Risks/study notes: very narrow API contract test; it asserts rather than reporting nuanced failures, and assumes `"invisible"` is a valid alias.

## `sources/bpf-next/tools/testing/selftests/proc/proc-loadavg-001.c`
- Purpose: checks that `/proc/loadavg` reports the last PID correctly inside a fresh PID namespace.
- Important symbols: `unshare(CLONE_NEWPID)`, then child reads `/proc/loadavg` and inspects the final `" 1\n"` and later `" 2\n"` suffix after creating another process.
- Dependencies/integration: relies on PID namespaces, `/proc/loadavg` formatting, and `waitpid()`. Returns `4` on `ENOSYS`/`EPERM`.
- Risks/study notes: validation is intentionally minimal and format-fragile; it only inspects the trailing PID token, not the rest of the file.

## `sources/bpf-next/tools/testing/selftests/proc/proc-maps-race.c`
- Purpose: kselftest harness for `/proc/$pid/maps` tearing under concurrent VMA mutation, plus `PROCMAP_QUERY` ioctl consistency checks.
- Important symbols: fixture `proc_maps_race`; shared `vma_modifier_info`; staged state machine in `enum test_state`; mutation pairs `split_vma/merge_vma`, `shrink_vma/expand_vma`, `remap_vma/patch_vma`; `query_addr_at()` wraps `ioctl(PROCMAP_QUERY)`.
- Dependencies/integration: depends on `kselftest_harness.h`, `pthread` process-shared mutex/condvar state sync, `mmap/mremap/mprotect`, `/proc/$pid/maps`, and the procfs ioctl ABI in `linux/fs.h`.
- Risks/study notes: test logic intentionally tolerates some mixed observations but not others; boundary parsing assumes page-sized reads and newline placement are stable enough; it is strong coverage for procfs iterator consistency, not general mmap correctness.

## `sources/bpf-next/tools/testing/selftests/proc/proc-multiple-procfs.c`
- Purpose: verifies that separately mounted procfs instances with different `hidepid` options are distinct superblocks.
- Important symbols: mounts procfs twice under temp dirs, stats `meminfo` in each mount, then asserts `st_dev` differs.
- Dependencies/integration: uses `mkdtemp`, `mount("proc", ..., "hidepid=N")`, `stat`, and `umount`.
- Risks/study notes: leaves temp directories behind; only checks device number separation, not per-mount behavioral differences.

## `sources/bpf-next/tools/testing/selftests/proc/proc-net-dev-lseek.c`
- Purpose: tests that `lseek(fd, 0, SEEK_SET)` works on `/proc/net/dev` and truly rewinds the file.
- Important symbols: creates fresh net namespace via `unshare(CLONE_NEWNET)` for deterministic contents; reads file twice with rewind and compares byte-for-byte.
- Dependencies/integration: depends on network namespaces and `/proc/net/dev` seek semantics. Returns `4` on namespace unavailability.
- Risks/study notes: explicitly avoids validating file contents beyond non-emptiness; ABI target is seek behavior only.

## `sources/bpf-next/tools/testing/selftests/proc/proc-pid-vm.c`
- Purpose: x86_64-focused selftest that fabricates a tiny one-page ELF, executes it from an unnamed tmpfile, has it unmap almost everything, then validates multiple `/proc/$pid/*` VM views and `PROCMAP_QUERY`.
- Important symbols: `make_private_tmp()` isolates mounts; `make_exe()` writes an ELF64 header + phdr + raw `payload`; `vsyscall()` probes extra VMA expectations; main validates `/proc/$pid/maps`, `smaps`, `smaps_rollup`, `statm`, and `ioctl(PROCMAP_QUERY)`.
- Dependencies/integration: depends on x86_64 ELF layout constants, `execveat(AT_EMPTY_PATH)`, tmpfs `/tmp`, procfs formatting, `linux/fs.h` query ABI, and optional vsyscall presence.
- Risks/study notes: heavily ABI-coupled and architecture-specific; many assertions are exact string/layout checks, including fixed `MAPS_OFFSET`; useful for studying procfs VM-reporting contracts and the new procmap ioctl.

## `sources/bpf-next/tools/testing/selftests/proc/proc-pidns.c`
- Purpose: kselftest harness covering procfs `pidns=` mount targeting via string path, fsconfig string, fsconfig fd, and reconfiguration failure cases.
- Important symbols: fixture `ns` captures host mount/pid namespaces and builds a detached “dummy” pid namespace bind-mounted at `/tmp/dummy/pidns`; tests validate visibility using `access()`/`faccessat()` and expected `-ENOENT`/`-EBUSY`.
- Dependencies/integration: uses `unshare`, `setns`, `fsopen/fsconfig/fsmount`, bind mounts, tmpfs-backed `/tmp`, and `kselftest_harness.h`.
- Risks/study notes: relies on many transitive libc/kernel declarations through included headers; tests behavior by file reachability rather than inspecting mount metadata directly.

## `sources/bpf-next/tools/testing/selftests/proc/proc-self-isnt-kthread.c`
- Purpose: sanity-check that `/proc/self/status` marks a normal userspace task as not a kernel thread.
- Important symbols: reads status file and asserts presence of `Kthread:\t0\n`.
- Dependencies/integration: only depends on procfs status formatting.
- Risks/study notes: exact substring match makes it sensitive to status-field renames or formatting changes.

## `sources/bpf-next/tools/testing/selftests/proc/proc-self-map-files-001.c`
- Purpose: validates accepted and rejected pathname encodings for `/proc/self/map_files/<start>-<end>` on a normal mapping.
- Important symbols: `pass()` expects `readlink()` success; `fail()` expects `ENOENT`; test maps one page from `/dev/zero` and exercises malformed variants with spaces, leading zeroes, and oversize hex.
- Dependencies/integration: depends on `/proc/self/map_files` dentry parsing and `mmap` address reporting.
- Risks/study notes: only checks name parsing, not target string content; address-width branches on `sizeof(long)`.

## `sources/bpf-next/tools/testing/selftests/proc/proc-self-map-files-002.c`
- Purpose: same pathname parser test as `001`, but stresses minimum-address handling by forcing a low virtual address mapping.
- Important symbols: loops with `MAP_FIXED` from address 0 upward until a low mapping succeeds, then reuses the same `pass()/fail()` matrix.
- Dependencies/integration: depends on `vm.mmap_min_addr` and low-VA mapping policy, plus `/proc/self/map_files`.
- Risks/study notes: failure mode is environmental (`mmap doesn't like you`); behavior varies with LSM/min-addr settings, but once mapping succeeds the parser checks are identical.

## `sources/bpf-next/tools/testing/selftests/proc/proc-self-syscall.c`
- Purpose: confirms `/proc/self/syscall` reflects the currently executing syscall arguments.
- Important symbols: `sys_read()` issues raw `SYS_read`; expected prefix string is constructed from `SYS_read`, `fd`, buffer pointer, and length, then compared against `/proc/self/syscall` output.
- Dependencies/integration: depends on procfs syscall-reporting semantics and stable direct syscall entry, not libc wrappers.
- Risks/study notes: compares only a prefix, which is deliberate because trailing fields are architecture-specific.

## `sources/bpf-next/tools/testing/selftests/proc/proc-self-wchan.c`
- Purpose: validates `/proc/self/wchan` for the running task in a simple active context.
- Important symbols: reads one byte and expects `'0'`; returns `4` if file is absent.
- Dependencies/integration: depends on procfs `wchan` availability.
- Risks/study notes: this is a minimal semantic check; it assumes an actively running task reports `0`.

## `sources/bpf-next/tools/testing/selftests/proc/proc-subset-pid.c`
- Purpose: tests `mount -t proc -o subset=pid` hiding all non-pid top-level proc entries except `self` and `thread-self`.
- Important symbols: `make_private_proc()` unshares mount namespace and remounts `/proc`; `string_is_pid()` validates numeric names; main iterates `readdir()` and separately confirms `/proc/cpuinfo` readlink/open fail `ENOENT`.
- Dependencies/integration: mount namespace support plus procfs `subset=pid` mount option.
- Risks/study notes: validates directory entry types too, so it is stricter than pure visibility checks.

## `sources/bpf-next/tools/testing/selftests/proc/proc-tid0.c`
- Purpose: regression test that `/proc/<pid>/task` never exposes a bogus `"0"` TID during thread churn.
- Important symbols: child endlessly creates and joins threads; parent repeatedly scans `/proc/<pid>/task`; `alarm(1)` plus `sigalrm()` exits success if no bad entry is seen within 1 second.
- Dependencies/integration: depends on procfs task enumeration during high thread turnover.
- Risks/study notes: race-based test with bounded runtime; success means “not observed in one second,” so it is probabilistic by design.

## `sources/bpf-next/tools/testing/selftests/proc/proc-uptime-001.c`
- Purpose: checks monotonicity of `/proc/uptime` boot time and `CLOCK_BOOTTIME` in a single-threaded loop.
- Important symbols: `proc_uptime(fd)` and `clock_boottime()` come from `proc-uptime.h`; loop runs until uptime advances by 100 centiseconds.
- Dependencies/integration: depends on helper parsing in `proc-uptime.h` and the kernel’s boottime clock.
- Risks/study notes: intentionally ignores idle-time monotonicity; comparison is centisecond-granularity.

## `sources/bpf-next/tools/testing/selftests/proc/proc-uptime-002.c`
- Purpose: same monotonicity check as `001`, but while repeatedly changing CPU affinity across possible CPUs.
- Important symbols: raw `sched_getaffinity`/`sched_setaffinity` wrappers discover mask size and iterate one-bit CPU masks; failed `setaffinity` calls are tolerated for nonexistent CPUs.
- Dependencies/integration: depends on affinity syscalls plus `proc-uptime.h`.
- Risks/study notes: good stress case for cross-CPU timebase consistency; still uses centisecond resolution and ignores restore of the original affinity mask.

## `sources/bpf-next/tools/testing/selftests/proc/proc-uptime.h`
- Purpose: shared helpers for proc uptime tests.
- Important symbols: `clock_boottime()` returns centiseconds from `CLOCK_BOOTTIME`; `proc_uptime(int fd)` parses the first uptime field from `/proc/uptime` using `pread()` and `xstrtoull()` from `proc.h`.
- Dependencies/integration: includes `proc.h`; assumes fixed `seconds.centiseconds` formatting and only consumes two fractional digits.
- Risks/study notes: parser is intentionally strict and assert-heavy; any formatting drift in `/proc/uptime` trips the test.

## `sources/bpf-next/tools/testing/selftests/proc/proc.h`
- Purpose: tiny utility header shared by proc selftests.
- Important symbols: raw `sys_getpid()`, `sys_gettid()`, `streq()`, strict decimal parser `xstrtoull()`, and `xreaddir()` that asserts `readdir()` either succeeds or hits clean EOF.
- Dependencies/integration: wraps libc + raw syscalls for callers that want direct kernel behavior.
- Risks/study notes: `xstrtoull()` only accepts non-negative decimal and aborts on unexpected input; this keeps tests simple but inflexible.

## `sources/bpf-next/tools/testing/selftests/proc/read.c`
- Purpose: broad procfs smoke test that recursively reads/seeks regular files, reads symlinks, and writes selected writable control files.
- Important symbols: `f_reg()`, `f_reg_write()`, `f_lnk()`, recursive walker `f()`. Special cases write `"h"` to `/proc/sysrq-trigger` and `"1"` to `clear_refs` files.
- Dependencies/integration: uses `proc.h`, `openat`/`readlinkat`, `fstatfs` check for procfs magic `0x9fa0`, and directory entry types.
- Risks/study notes: aggressive but intentionally tolerant of `open`/`write` failures; assumes `d_type` is meaningful and complete, which may not hold on every filesystem layer but is expected for procfs.

## `sources/bpf-next/tools/testing/selftests/proc/self.c`
- Purpose: verifies `/proc/self` symlink target equals the current TGID.
- Important symbols: `sys_getpid()` from `proc.h`, `readlink("/proc/self")`, and `streq()`.
- Dependencies/integration: shared proc helpers.
- Risks/study notes: pure symlink-target check; no namespace or pid translation complexity is exercised.

## `sources/bpf-next/tools/testing/selftests/proc/setns-dcache.c`
- Purpose: regression test that `setns(CLONE_NEWNET)` changes `/proc/net` content even if the old proc dentry is cached.
- Important symbols: parent creates distinguishing AF_UNIX socket in first netns, child unshares a second netns, parent opens `/proc/net/unix` before `setns()`, then after switching expects only the header line.
- Dependencies/integration: network namespaces, `setns`, procfs `/proc/net/unix`, and dcache coherency.
- Risks/study notes: comment notes `CONFIG_UNIX` dependency; it validates by full-file equality with the empty-namespace header.

## `sources/bpf-next/tools/testing/selftests/proc/setns-sysvipc.c`
- Purpose: analogous to `setns-dcache.c`, but for IPC namespaces and `/proc/sysvipc/shm`.
- Important symbols: creates a SysV shared memory segment to distinguish the first namespace, primes dcache, switches to child IPC namespace, then expects one of two exact header strings (`S32` or `S64`).
- Dependencies/integration: IPC namespaces, `shmget`, `setns`, `/proc/sysvipc/shm`.
- Risks/study notes: handles two width variants only; if procfs column formatting changes, the test will fail.

## `sources/bpf-next/tools/testing/selftests/proc/thread-self.c`
- Purpose: verifies `/proc/thread-self` resolves to `<tgid>/task/<tid>` for both the main thread and a cloned thread.
- Important symbols: worker `f()` builds expected path from raw `sys_getpid/sys_gettid`; main uses `clone(CLONE_THREAD|CLONE_SIGHAND|CLONE_VM)` with mmap’d stack.
- Dependencies/integration: depends on procfs thread-self symlink semantics and Linux threading clone flags.
- Risks/study notes: main thread pauses forever after spawning the side thread; the side thread exits the process via `exit(0)`, which is how the test terminates.

## `sources/bpf-next/tools/testing/selftests/pstore/Makefile`
- Purpose: kselftest build/run manifest for pstore tests.
- Important symbols/configuration: `TEST_PROGS := pstore_tests pstore_post_reboot_tests`, `TEST_FILES := common_tests pstore_crash_test`, custom `run_crash` target invoking the crash script, and `EXTRA_CLEAN := logs/* *uuid`.
- Dependencies/integration: includes `../lib.mk`, so it plugs into the standard selftests harness.
- Risks/study notes: comments state a pstore backend must already be registered; build file itself does not enforce that prerequisite.

## `sources/bpf-next/tools/testing/selftests/ptp/Makefile`
- Purpose: build manifest for PTP selftests.
- Important symbols/configuration: compiles generated program `testptp`, installs shell test `phc.sh`, adds `$(KHDR_INCLUDES)` and links `-lrt`.
- Dependencies/integration: standard `lib.mk` selftests integration.
- Risks/study notes: `phc.sh` is runtime-device dependent, while `testptp` is a generic utility/test binary.

## `sources/bpf-next/tools/testing/selftests/ptp/phc.sh`
- Purpose: shell selftest for PTP hardware clock control paths via `phc_ctl`.
- Important symbols: test list `settime`, `adjtime`, `adjfreq`; skip code `4`; helpers `require_command`, `phc_sanity`, `check_err`, `log_test`, `cleanup`.
- Dependencies/integration: requires root, a provided PTP device argument, and the external `phc_ctl` tool. Uses kselftest exit conventions.
- Risks/study notes: parses localized command output by forcing `LC_ALL=C`; test precision is integer-second based and assumes device operations complete as expected after `wait`.

## `sources/bpf-next/tools/testing/selftests/ptp/ptpchmaskfmt.sh`
- Purpose: debug helper to reformat decimal debugfs timestamp-mask values as hexadecimal.
- Important symbols: reads a single file path argument and prints each whitespace-separated integer as `0x%08X`.
- Dependencies/integration: simple bash utility, not a kselftest on its own.
- Risks/study notes: uses `for int in $(cat ...)`, so it intentionally tokenizes on shell whitespace and would mishandle unexpected non-numeric formatting.

## `sources/bpf-next/tools/testing/selftests/ptp/testptp.c`
- Purpose: large userspace exerciser for the Linux PTP clock ioctl and clock API surface.
- Important symbols: CLI option parser in `main`; wrappers/helpers `clock_adjtime()` fallback, `get_clockid(fd)`, `ppb_to_scaled_ppm()`, `pctns()`, `do_flag_test()`. Supports capability queries, time/frequency/phase adjustments, EXTS timestamps, perout, PPS, pin configuration, system offset ioctls, cross timestamps, and debugfs mask channel enablement.
- Dependencies/integration: relies on `/dev/ptp*`, `linux/ptp_clock.h`, `clock_gettime/clock_settime/clock_adjtime`, many PTP ioctls, and `-lrt`.
- Risks/study notes: mixes test and diagnostic utility roles; most operations print errors rather than asserting. The interactive `-F` path intentionally keeps the device open for external debugfs verification.

## `sources/bpf-next/tools/testing/selftests/ptp/testptp.mk`
- Purpose: standalone makefile for building `testptp` outside the kselftest `lib.mk` flow.
- Important symbols/configuration: `CC=$(CROSS_COMPILE)gcc`, `INC=-I$(KBUILD_OUTPUT)/usr/include`, `LDLIBS=-lrt`, `PROGS=testptp`.
- Dependencies/integration: expects generated kernel UAPI headers in `$(KBUILD_OUTPUT)/usr/include`.
- Risks/study notes: older style than the selftests `Makefile`; useful as a direct build recipe reference.

## `sources/bpf-next/tools/testing/selftests/ptrace/Makefile`
- Purpose: build manifest for ptrace selftests.
- Important symbols/configuration: forces `-std=c99 -pthread -Wall $(KHDR_INCLUDES)` and lists generated test progs `get_syscall_info set_syscall_info peeksiginfo vmaccess get_set_sud`.
- Dependencies/integration: standard `../lib.mk`.
- Risks/study notes: pthread is needed by `vmaccess`; other tests primarily use the harness.

## `sources/bpf-next/tools/testing/selftests/ptrace/get_set_sud.c`
- Purpose: harness test for ptrace get/set of syscall user dispatch configuration.
- Important symbols: raw `sys_ptrace()`, `struct ptrace_sud_config`, child `PTRACE_TRACEME` + `SIGSTOP`, parent tests `PTRACE_GET_SYSCALL_USER_DISPATCH_CONFIG` defaults then `PTRACE_SET_*` and readback.
- Dependencies/integration: depends on `linux/ptrace.h`, `PR_SYS_DISPATCH_*` constants, and `kselftest_harness.h`.
- Risks/study notes: only validates a simple config round-trip, not runtime dispatch behavior.

## `sources/bpf-next/tools/testing/selftests/ptrace/get_syscall_info.c`
- Purpose: verifies kernel `PTRACE_GET_SYSCALL_INFO` entry/exit semantics against a fixed syscall sequence.
- Important symbols: `args[][7]` expected syscall nr/args, `exit_param[]` expected results, `sys_ptrace()`, and stop-loop keyed by `ptrace_stop`.
- Dependencies/integration: `PTRACE_TRACEME`, `PTRACE_SETOPTIONS(PTRACE_O_TRACESYSGOOD)`, `PTRACE_SYSCALL`, and `struct ptrace_syscall_info`.
- Risks/study notes: architecture-agnostic only insofar as the chosen syscalls and ABI fields match expectations; size checks on returned structures make this an ABI contract test, not just semantic validation.

## `sources/bpf-next/tools/testing/selftests/ptrace/peeksiginfo.c`
- Purpose: tests `PTRACE_PEEKSIGINFO` for private and shared pending-signal queues plus error paths.
- Important symbols: raw signal queue syscalls `rt_sigqueueinfo`/`rt_tgsigqueueinfo`; `check_direct_path()` validates signal order/content; `check_error_paths()` probes invalid flags, partially read-only buffers, and `EFAULT`.
- Dependencies/integration: ptrace, realtime signals, mmap protection behavior, and per-thread vs process-wide signal queues.
- Risks/study notes: uses fixed custom `si_code` values and blocked `SIGRTMIN`; behavior is very Linux-specific.

## `sources/bpf-next/tools/testing/selftests/ptrace/set_syscall_info.c`
- Purpose: exercises `PTRACE_SET_SYSCALL_INFO` by mutating syscall number, arguments, and exit values mid-trace, then confirming both ptrace-visible state and actual tracee results.
- Important symbols: `si[]` table of before/after entry+exit expectations; helpers `check_psi_entry()` and `check_psi_exit()`; `sys_ptrace()`; global `tracee_pid` / `ptrace_stop`.
- Dependencies/integration: depends on `PTRACE_SYSCALL`, `PTRACE_GET_SYSCALL_INFO`, `PTRACE_SET_SYSCALL_INFO`, and raw syscalls in the child. Includes special `kernel_ulong_t` handling for MIPS N32.
- Risks/study notes: one of the stronger ABI tests here; it verifies actual behavioral mutation, not just metadata rewrites.

## `sources/bpf-next/tools/testing/selftests/ptrace/vmaccess.c`
- Purpose: regression tests around ptrace/vm access when `de_thread` and `cred_guard_mutex` interactions could deadlock or reject access.
- Important symbols: helper `thread()` does `PTRACE_TRACEME`; `TEST(vmaccess)` opens `/proc/$pid/mem` during exec transition; `TEST(attach)` checks early `PTRACE_ATTACH` fails `EAGAIN`, then later succeeds after exec completion.
- Dependencies/integration: `pthread`, `/proc/$pid/mem`, ptrace attach semantics, and harness macros.
- Risks/study notes: uses `sleep(1)` sequencing, so it is race-sensitive; asserts on a very specific early error path.

## `sources/bpf-next/tools/testing/selftests/rcutorture/Makefile`
- Purpose: trivial wrapper that launches a canned short rcutorture KVM run.
- Important symbols/configuration: `all:` target runs `tools/testing/selftests/rcutorture/bin/kvm.sh --duration 10 --configs TREE01`.
- Dependencies/integration: assumes top-level kernel tree layout and KVM/qemu tooling configured for `kvm.sh`.
- Risks/study notes: not a normal compile-only makefile; invoking `make` here triggers orchestration.

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/config2csv.sh`
- Purpose: converts torture scenario config fragments and optional `.boot` files into a CSV matrix.
- Important symbols: scenario selection via explicit args or `CFLIST`, temporary generated awk program in `$T/p.awk`, merged key/value extraction into columns.
- Dependencies/integration: expects scenario files in current directory; treats bare tokens in `.boot` as `key=?`.
- Risks/study notes: heavy text processing with `sed/grep/awk`; key collisions across config and boot params are flattened into one namespace.

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/configNR_CPUS.sh`
- Purpose: derives an expected CPU count from a config fragment.
- Important symbols: returns `1` for `CONFIG_SMP=n`, otherwise extracts `CONFIG_NR_CPUS=...`, else falls back to `cpus2use.sh`.
- Dependencies/integration: used by the KVM orchestration scripts to size guest vCPU allocation.
- Risks/study notes: only understands these two Kconfig signals; all other topology decisions are delegated.

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/config_override.sh`
- Purpose: overlays one Kconfig fragment on another, removing conflicting base assignments before concatenating the override.
- Important symbols: generates a shell pipeline script from the override’s keys, filters the base through `grep -v`, then appends the override.
- Dependencies/integration: consumed by several config-generation paths.
- Risks/study notes: line-oriented and simplistic; it assumes each relevant setting is a single `KEY=...` line.

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/configcheck.sh`
- Purpose: validates a built `.config` against a template fragment.
- Important symbols: helper shell functions `test_kconfig_enabled()` and `test_kconfig_disabled()`; strips quotes, handles `#CHECK#` prefix, and sources generated shell snippets.
- Dependencies/integration: called after config generation and during result rechecks.
- Risks/study notes: output is intentionally sparse (`:CONFIG_...:` messages); template semantics are limited to “must equal value” or “must be disabled.”

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/configinit.sh`
- Purpose: creates and normalizes a kernel `.config` from a spec fragment.
- Important symbols: builds update script to drop conflicting lines from generated defconfig, appends requested fragment, runs `make oldconfig`, then `configcheck.sh`.
- Dependencies/integration: respects `TORTURE_TRUST_MAKE`, `TORTURE_KMAKE_ARG`, and `TORTURE_DEFCONFIG`; emits build logs into a results dir.
- Risks/study notes: exits `0` even after running `configcheck.sh`; callers must inspect output/logs for mismatches.

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/console-badness.sh`
- Purpose: filters console logs for suspicious crash/warning patterns while excluding known benign noise.
- Important symbols: a broad first `grep -E` for bug/warn signatures, followed by several negative greps for expected false positives.
- Dependencies/integration: typically used in higher-level console parsing.
- Risks/study notes: signature-based and heuristic; false positives/negatives depend on kernel log wording.

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/cpus2use.sh`
- Purpose: estimates how many host CPUs rcutorture should consume.
- Important symbols: honors `TORTURE_ALLOTED_CPUS`, otherwise counts CPUs from `/proc/cpuinfo`, optionally uses `mpstat` idle percentage, then clamps to at least 1 and at least 10% of total.
- Dependencies/integration: fallback used by `configNR_CPUS.sh` and scheduling logic.
- Risks/study notes: host-side heuristic, not topology-aware; if `mpstat` is absent it assumes all CPUs are usable.

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/functions.sh`
- Purpose: shared shell library for the rcutorture orchestration stack.
- Important symbols: argument validation (`checkarg`), config/boot helpers (`configfrag_*`), timing (`get_starttime*`), QEMU selection and argument generation (`identify_*`, `specify_qemu_*`), logging helpers (`print_bug`, `print_warning`), and `extract_ftrace_from_console`.
- Dependencies/integration: nearly every `kvm*.sh` script sources this file.
- Risks/study notes: this is core infrastructure; changes here cascade widely. Many helpers inspect unquoted strings and shell-expand command output, so input assumptions matter.

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/jitter.sh`
- Purpose: background workload generator that injects randomized sleep/spin jitter on random CPUs during test runs.
- Important symbols: stop file `$jittering`, random CPU selection from sysfs online CPUs plus non-hotpluggable CPUs, `taskset -c -p`, and `timecheck()` for microsecond-ish spin duration.
- Dependencies/integration: launched by `jitterstart.sh` and referenced via `TORTURE_JITTER_START/STOP`.
- Risks/study notes: coarse timing and repeated `date`/`awk` calls make it noisy but not precise; it exits when the sentinel file disappears.

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/jitterstart.sh`
- Purpose: starts N `jitter.sh` workers and creates the shared stop-file sentinel.
- Important symbols: writes `${jittering_dir}/jittering` and backgrounds workers indexed `1..N`.
- Dependencies/integration: intended to be sourced/executed by the run scripts.
- Risks/study notes: no per-worker tracking beyond shell `wait`; assumes `jitter.sh` is on `PATH`.

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/jitterstop.sh`
- Purpose: stops all jitter workers by removing the sentinel file and waiting for child jobs.
- Important symbols: `rm -f ${jittering_dir}/jittering` then `wait`.
- Dependencies/integration: complement to `jitterstart.sh`.
- Risks/study notes: only waits for children of the current shell context.

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/kcsan-collapse.sh`
- Purpose: summarizes KCSAN bug lines across all `console.log` files in a results tree.
- Important symbols: gated by `TORTURE_KCONFIG_KCSAN_ARG`; extracts `BUG: KCSAN:` lines, strips timestamps, deduplicates, and writes `$resultsdir/kcsan.sum`.
- Dependencies/integration: invoked by end-of-run reporting.
- Risks/study notes: summary granularity is per exact bug line, not deeper stack grouping.

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/kvm-again.sh`
- Purpose: reruns an existing results directory by reusing prior built artifacts and transforming stored `qemu-cmd` files.
- Important symbols: option parser for `--bootargs`, `--duration`, `--link`, `--remote`, etc.; copies or reuses the old run tree; rewrites `qemu-cmd` files using `kvm-transform.sh`; then executes batches or dry-runs.
- Dependencies/integration: sources `functions.sh`, expects prior `scenarios` and `torture_suite` metadata, and calls `kvm-end-run-stats.sh`.
- Risks/study notes: supports several copy/link modes including in-place reuse; correctness depends on previous run tree shape and preserved qemu metadata comments.

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/kvm-assign-cpus.sh`
- Purpose: emits awk assignments describing NUMA/cache-derived CPU groupings.
- Important symbols: walks sysfs `node*/cpu*/cache/index*/shared_cpu_list`, chooses a “split index,” and prints `cpu[node][idx]`, `nodecpus[node]`, `numnodes`.
- Dependencies/integration: feeds `kvm-get-cpus-script.sh` for affinity distribution.
- Risks/study notes: best-effort only; on missing sysfs structure it emits awk comments rather than failing hard.

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/kvm-build.sh`
- Purpose: builds a KVM-bootable kernel for a torture scenario.
- Important symbols: appends initrd/virtio config, calls `configinit.sh`, then parallel `make`; rejects builds with compile/link errors or RCU-related warnings.
- Dependencies/integration: consumes `TORTURE_*` environment knobs and writes logs into the scenario result dir.
- Risks/study notes: warning scan is broad enough to treat some warnings as fatal; build success is coupled to initrd generation and virtio availability.

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/kvm-end-run-stats.sh`
- Purpose: end-of-run summarizer for a results directory.
- Important symbols: logs timestamps, runs `kcsan-collapse.sh`, invokes `kvm-recheck.sh`, appends its output to `log`, and returns the recheck exit code.
- Dependencies/integration: sources `functions.sh`.
- Risks/study notes: summary quality entirely depends on downstream recheck scripts.

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/kvm-find-errors.sh`
- Purpose: opens build/runtime diagnostic files in an editor for manual inspection.
- Important symbols: scans `Make.out` for errors/warnings and `console.log.diags` counterparts, defaulting to `$EDITOR` or `vi`.
- Dependencies/integration: often driven indirectly by `kvm-recheck.sh` with `EDITOR=echo` to count errors without interactive editing.
- Risks/study notes: behavior changes materially with `EDITOR`; file discovery conventions (`*.diags`) are part of the contract.

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/kvm-get-cpus-script.sh`
- Purpose: generates an awk helper that hands out the next N CPUs in topology-informed order and can persist allocator state.
- Important symbols: generated functions `gotcpus()`, `nextcpus(n)`, and `dumpcpustate()`, seeded from `kvm-assign-cpus.sh` output and optional state file.
- Dependencies/integration: used by batch/run scripts to spread QEMU affinity assignments.
- Risks/study notes: state persistence only makes sense if the underlying machine topology has not changed.

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/kvm-recheck-lock.sh`
- Purpose: extracts simple locktorture progress metrics from a scenario result directory.
- Important symbols: parses final `Writes: Total:` count from `console.log`, derives per-second rate from `locktorture.shutdown_secs` in `qemu-cmd`.
- Dependencies/integration: scenario-specific plugin for `kvm-recheck.sh`.
- Risks/study notes: purely grep/sed-based; absent markers just produce `-------`.

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/kvm-recheck-rcu.sh`
- Purpose: extracts rcutorture progress and selected warning signals from `console.log`.
- Important symbols: GP count from `ver:`, end-test state extraction, forward-progress line extraction, and “Reader Batch close calls” heuristic that escalates to warning/bug.
- Dependencies/integration: sources `functions.sh`; used by `kvm-recheck.sh` for `TORTURE_SUITE=rcu`.
- Risks/study notes: heuristics are suite-specific and log-format dependent; it may emit `console.log.rcu.diags` for suspicious close-call rates.

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/kvm-recheck-rcuscale-ftrace.sh`
- Purpose: analyzes rcuscale runs using ftrace dump data when available.
- Important symbols: parses `rcu_exp_grace_period` start/end/done trace lines, builds histograms and percentiles, tracks piggybacking and lost events.
- Dependencies/integration: fallback/priority analyzer called by `kvm-recheck-rcuscale.sh`.
- Risks/study notes: requires enough ftrace records; otherwise exits nonzero so the caller can fall back to printk-based analysis.

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/kvm-recheck-rcuscale.sh`
- Purpose: rcuscale result summarizer, preferring ftrace analysis and otherwise parsing printk output.
- Important symbols: invokes `kvm-recheck-rcuscale-ftrace.sh`; awk fallback computes histogram and percentiles from `writer-duration` lines plus grace-period/batch counts.
- Dependencies/integration: scenario-specific plugin for `kvm-recheck.sh`.
- Risks/study notes: two-path analysis means output format depends on what data was captured.

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/kvm-recheck-refscale.sh`
- Purpose: summarizes refscale reader timing results from printk output.
- Important symbols: awk parser keyed on `Runs Time(ns)` table; computes sorted points, average, median, min, max.
- Dependencies/integration: scenario-specific plugin for `kvm-recheck.sh`.
- Risks/study notes: assumes a very specific text table layout.

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/kvm-recheck-scf.sh`
- Purpose: summarizes `scftorture` handler invocation count and rate.
- Important symbols: extracts `scf_invoked_count ver:` from `console.log` and optional per-second rate from `scftorture.shutdown_secs`.
- Dependencies/integration: scenario-specific plugin for `kvm-recheck.sh`.
- Risks/study notes: minimal summary only; no deeper diagnostics.

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/kvm-recheck.sh`
- Purpose: top-level result checker over one or more rcutorture run trees.
- Important symbols: loops through scenario dirs, dispatches suite-specific `kvm-recheck-${TORTURE_SUITE}.sh`, runs `configcheck.sh`, `parse-build.sh`, `parse-console.sh`, aggregates KCSAN summaries, and counts build/runtime/config errors.
- Dependencies/integration: central post-processing entry point; relies on directory conventions from `kvm.sh`/`kvm-test-*`.
- Risks/study notes: shell-heavy and convention-heavy; missing files are interpreted as build failures, qemu failures, or build-only runs depending on markers present.

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/kvm-remote-noreap.sh`
- Purpose: periodically touches files in a remote run directory to keep tmp-cleaning services from reaping them.
- Important symbols: loop over `find "$pathname" -type f -exec touch -c`.
- Dependencies/integration: launched by remote orchestration.
- Risks/study notes: simple keepalive; stops only when the directory vanishes.

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/kvm-remote.sh`
- Purpose: distributes KVM torture batches across remote systems.
- Important symbols: can start from a fresh `kvm.sh --buildonly` run or an existing run; packages bins/results into a tarball; generates per-batch `kvm-remote-N.sh` launchers; uses ssh/scp-over-stdin, `checkremotefile()`, `startbatches()`, and final result collection.
- Dependencies/integration: deeply tied to the local run-tree structure, ssh availability, and helper scripts like `kvm-again.sh`, `kvm-end-run-stats.sh`.
- Risks/study notes: operationally complex; recovery logic mostly handles transient ssh failures by retrying, but state is still file/sentinel based.

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/kvm-series.sh`
- Purpose: runs the same config set across a series of commits, building first and then executing successful builds.
- Important symbols: enumerates commits via `git log --pretty=format:%h`, launches `kvm.sh --build-only` per config/commit, records runnable cases in `torunlist`, then runs them via `kvm-again.sh` with CPU-budget batching.
- Dependencies/integration: depends on git state, `kvm.sh`, `kvm-again.sh`, and the standard results directory layout.
- Risks/study notes: explicitly not a `git bisect` replacement; it rewrites checkout state and assumes current tree is safe to detach/rebuild.

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/kvm-test-1-run-batch.sh`
- Purpose: runs one batch of already-prepared scenario directories concurrently.
- Important symbols: validates scenario names, sources qemu settings from the first `qemu-cmd`, starts jitter, computes affinities via `kvm-get-cpus-script.sh`, backgrounds `kvm-test-1-run-qemu.sh` per scenario, waits for `build.run` sentinels to disappear.
- Dependencies/integration: sits between high-level batching and per-QEMU execution.
- Risks/study notes: affinity allocation is stateful across scenarios in the batch; scenario naming restrictions are enforced with a regex.

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/kvm-test-1-run-qemu.sh`
- Purpose: executes one `qemu-cmd` scenario, monitors it for timeout/hang, and records pid/affinity/retval metadata.
- Important symbols: decorates the raw QEMU command with optional `taskset`, redirects output, captures pid in `qemu-pid`, watches runtime against `seconds` and `TORTURE_SHUTDOWN_GRACE`, and kills hung QEMU.
- Dependencies/integration: depends on comment metadata appended to `qemu-cmd` by `kvm-test-1-run.sh`.
- Risks/study notes: hang detection is heuristic and console-log driven; GDB mode pauses timeouts and expects manual interaction.

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/kvm-test-1-run.sh`
- Purpose: per-scenario build-and-run driver that produces `qemu-cmd`, builds kernels if needed, and optionally boots/tests them.
- Important symbols: `config_override_param()` merges Kconfig sources; reuses existing kernels for reruns; invokes `kvm-build.sh`; computes vCPU count using `configNR_CPUS.sh` and boot-param reducers; emits a “bare-metal” reproduction recipe; stores `qemu-cmd` plus critical `#` metadata comments.
- Dependencies/integration: core bridge between config fragments and executable scenarios, used by `kvm.sh` and batch rerun flows.
- Risks/study notes: metadata comments in `qemu-cmd` are an ABI for downstream scripts; build-only mode is a first-class path.

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/kvm-transform.sh`
- Purpose: rewrites a stored `qemu-cmd` file for reuse with a different kernel image, console log path, duration, jitter dir, and optional bootargs overrides.
- Important symbols: generated awk script replaces `-serial`, `-kernel`, edits `*.shutdown_secs=`, rewrites `TORTURE_JITTER_*` comments, and removes old boot params shadowed by new ones.
- Dependencies/integration: used by `kvm-again.sh` and remote flows.
- Risks/study notes: assumes the QEMU command is on one line and filenames contain no whitespace; bootarg replacement is token-based.

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/kvm.sh`
- Purpose: top-level KVM torture orchestrator for building schedules, generating results trees, and executing batches.
- Important symbols: large option parser for configs, CPUs, duration, gdb, kasan/kcsan, remote, memory, jitter, etc.; file-locking via `flock` on `.kvm.sh.lock`; config derepetition and CPU sizing; greedy bin-packing into batches; generated shell script that exports `TORTURE_*` env, invokes `mktestid.sh`, runs batches, and calls `kvm-end-run-stats.sh`.
- Dependencies/integration: central entry point tying together nearly every other rcutorture helper. Assumes top-level kernel tree, mkinitrd availability, QEMU/KVM, and config fragment directories under `configs/$TORTURE_SUITE`.
- Risks/study notes: this is the main control plane. Many downstream scripts depend on exact result-tree files it emits (`batches`, `scenarios`, `qemu-cmd`, logs, markers).

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/mkinitrd.sh`
- Purpose: creates a tiny static initrd with a looping `init` program if one does not already exist.
- Important symbols: generates `init.c`, prefers `nolibc` on supported arches and falls back to static libc, then strips the binary.
- Dependencies/integration: called by `kvm.sh` unless `--no-initrd` is used; consumes `CROSS_COMPILE`.
- Risks/study notes: generated init just prints argv and loops with light userspace activity; build success depends on static toolchain support.

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/mktestid.sh`
- Purpose: snapshots source-tree identity for a run into `testid.txt`.
- Important symbols: records build directory, `git show --oneline --no-patch HEAD`, `git status`, and `git diff HEAD` if `.git` exists.
- Dependencies/integration: called when creating a run directory.
- Risks/study notes: useful provenance capture, but output size can grow with a dirty tree.

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/parse-build.sh`
- Purpose: build-log checker for RCU-focused warnings and errors.
- Important symbols: requires evidence of compilation (`CC` or trust-make markers), flags any `error:`, and treats warnings in `include/linux/*rcu*.h`, `kernel/rcu/*`, or undefined references as notable via `print_warning`.
- Dependencies/integration: sourced helpers from `functions.sh`; used during run and recheck phases.
- Risks/study notes: warning classification is intentionally RCU-centric, not generic compiler hygiene.
