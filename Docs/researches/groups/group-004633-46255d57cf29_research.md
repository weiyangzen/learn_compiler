## `sources/bpf-next/tools/testing/selftests/liveupdate/liveupdate.c`
Purpose: kselftest harness coverage for `/dev/liveupdate` basic device semantics and session/file-preservation ioctls.

Important symbols/configuration: `LIVEUPDATE_DEV`; fixture `liveupdate_device`; helpers `create_session()` wrapping `LIVEUPDATE_IOCTL_CREATE_SESSION` and `preserve_fd()` wrapping `LIVEUPDATE_SESSION_PRESERVE_FD`; tests cover open exclusivity, duplicate/distinct session names, memfd preservation, multi-session behavior, unsupported FD rejection, and double-preservation rejection.

Dependencies: `linux/liveupdate.h` ABI structs/ioctl numbers, `memfd_create()`, kselftest harness macros.

Integration role: direct syscall/ioctl conformance test for LUO userspace ABI, especially session namespace uniqueness and preserved-FD lifetime rules.

Risks: tests assume `/dev/liveupdate` exists or skip; contents checks validate only user-visible FD usability, not deeper kernel state; helper returns `-errno`, so assertions depend on stable errno mapping.

Study notes: preservation is modeled as session-scoped ownership plus global deduplication (`EBUSY` on second preserve), and sessions appear to remain valid after closing the main device FD.

## `sources/bpf-next/tools/testing/selftests/liveupdate/luo_kexec_simple.c`
Purpose: two-stage end-to-end LUO test spanning a single kexec reboot.

Important symbols/configuration: session constants `TEST_SESSION_NAME`, `TEST_MEMFD_TOKEN`, `STATE_SESSION_NAME`, `STATE_MEMFD_TOKEN`; `run_stage_1()` creates a state session plus one test session and daemonizes; `run_stage_2()` retrieves state/test sessions, restores preserved memfd, verifies payload, then finishes both sessions.

Dependencies: `luo_test_utils.h` orchestration helpers and kselftest logging.

Integration role: minimal orchestration client showing intended LUO lifecycle across reboot: create session, preserve memfd, keep process alive, reboot, retrieve, validate, finish.

Risks: correctness depends on external reboot choreography and persistent child survival; state tracking is itself stored in LUO, so state/session corruption can mask root cause.

Study notes: `main()` delegates all staging logic to `luo_test()`, so stage detection is centralized in shared utilities.

## `sources/bpf-next/tools/testing/selftests/liveupdate/luo_multi_session.c`
Purpose: multi-session kexec test covering empty sessions and sessions with multiple preserved files.

Important symbols/configuration: four named sessions (`SESSION_EMPTY_*`, `SESSION_FILES_*`), three memfd tokens/data constants, state session `kexec_multi_state`; stage 1 creates/populates sessions, stage 2 retrieves all sessions and validates expected preserved data.

Dependencies: shared LUO test utilities and kernel liveupdate ABI via those wrappers.

Integration role: exercises LUO session isolation and retrieval of multiple named sessions after reboot, including empty-session handling.

Risks: empty sessions are only checked for retrievability/finish, not contents; test assumes all session names stay unique and globally recoverable across reboot.

Study notes: good reference for expected user-facing LUO workflow when multiple sessions coexist concurrently.

## `sources/bpf-next/tools/testing/selftests/liveupdate/luo_test_utils.c`
Purpose: shared LUO userspace support library for device open, session create/retrieve/finish, memfd preserve/restore, stage tracking, daemonization, and CLI stage parsing.

Important symbols/configuration: `luo_open_device()`, `luo_create_session()`, `luo_retrieve_session()`, `create_and_preserve_memfd()`, `restore_and_verify_memfd()`, `luo_session_finish()`, `create_state_file()`, `restore_and_read_stage()`, `daemonize_and_wait()`, `luo_test()`.

Dependencies: `linux/liveupdate.h` structs/ioctls, `memfd_create`, `mmap`, `sysconf(_SC_PAGE_SIZE)`, `getopt_long`, kselftest exit helpers.

Integration role: central abstraction layer so individual LUO tests stay declarative; `luo_test()` decides stage by attempting to retrieve a designated state session.

Risks: `create_state_file()` intentionally leaks the state session FD until reboot; `restore_and_read_stage()` reads from current file offset without explicit seek; error propagation often relies on ambient `errno`, which can be stale after non-failing library calls.

Study notes: preserved memfds are written through shared mappings before preserve, implying LUO is expected to preserve backing object identity rather than copied bytes.

## `sources/bpf-next/tools/testing/selftests/liveupdate/luo_test_utils.h`
Purpose: public header for LUO selftest helpers.

Important symbols/configuration: `LUO_DEVICE`; `fail_exit()` macro embedding function/line and `strerror(errno)`; typedefs `luo_test_stage1_fn`, `luo_test_stage2_fn`; exported helper prototypes.

Dependencies: `linux/liveupdate.h`, `../kselftest.h`, libc `errno`/`string.h`.

Integration role: shared contract between simple/multi-session tests and utility implementation.

Risks: `fail_exit()` always prints current `errno`, so callers that fail on logical conditions without setting errno can emit misleading diagnostics.

Study notes: the API shape makes stage 1 own only `luo_fd`, while stage 2 additionally receives `state_session_fd`, reflecting detected persisted state.

## `sources/bpf-next/tools/testing/selftests/lkdtm/Makefile`
Purpose: build glue for LKDTM shell-based selftests.

Important symbols/configuration: `TEST_FILES := tests.txt`, `TEST_PROGS := stack-entropy.sh`, `TEST_GEN_PROGS` generated from first column of `tests.txt`, pattern rule installs `run.sh` under each generated test name.

Dependencies: `../lib.mk`, `awk`, `sed`, `install`.

Integration role: turns a single dispatcher script into many per-test executables named after LKDTM triggers.

Risks: generation depends on `tests.txt` syntax and comments being first-column-prefixed `#`; `$(OUTPUT)` must come from `lib.mk`, hence ordering note.

Study notes: build product naming is data-driven from `tests.txt`, not hardcoded in make rules.

## `sources/bpf-next/tools/testing/selftests/lkdtm/run.sh`
Purpose: generic runtime wrapper for one LKDTM crash/probe test.

Important symbols/configuration: debugfs paths `TRIGGER` and `CLEAR_ONCE`; derives test name from script basename; parses expected success text or `repeat:` prefix from `tests.txt`; saves baseline `dmesg`, triggers crash action via `cat > "$TRIGGER"`, diffs new log content, and classifies pass/fail/skip.

Dependencies: LKDTM debugfs interface, `dmesg`, `comm`, `grep`, `cut`, `mktemp`, root/write access.

Integration role: runtime engine behind make-generated per-test wrappers.

Risks: fragile against noisy concurrent kernel logs; assumes `tests.txt` uniquely matches `^#?name\b`; `comm --nocheck-order` diffing `dmesg` snapshots is approximate, not event-ID based.

Study notes: uses `cat` instead of shell redirection directly so signal delivery from the kernel hits the subprocess, not the shell script.

## `sources/bpf-next/tools/testing/selftests/lkdtm/stack-entropy.sh`
Purpose: empirically estimate kernel stack randomization entropy via repeated `REPORT_STACK` LKDTM triggers.

Important symbols/configuration: default `samples=1000`; follows `dmesg` continuously, repeatedly writes `REPORT_STACK`, then post-processes offsets and reports entropy as bit width of unique observed values.

Dependencies: LKDTM debugfs trigger, `dmesg --follow`, `tac`, `grep`, `awk`, `sort`, `uniq`, `bc`.

Integration role: specialized quantitative LKDTM test rather than string-match regression.

Risks: output parsing depends on exact kernel log phrasing (`Starting stack offset`, `Stack offset`); sample volume can stress log buffer; heuristic threshold is fixed at 5 bits.

Study notes: entropy calculation is `wc -L` of binary representation of unique-count, so it is effectively `ceil(log2(unique_offsets+1))`-style, not a full statistical estimate.

## `sources/bpf-next/tools/testing/selftests/locking/Makefile`
Purpose: minimal makefile for locking selftests.

Important symbols/configuration: `all:` empty to avoid accidental `run_tests`; `TEST_PROGS := ww_mutex.sh`.

Dependencies: `../lib.mk`.

Integration role: registers a shell-only selftest for wait/wound mutex module validation.

Risks: typo in comment (`ww_mutx`) is cosmetic; no generated binaries or extra compile coverage.

Study notes: structure indicates this directory is intentionally runtime-script-only.

## `sources/bpf-next/tools/testing/selftests/locking/ww_mutex.sh`
Purpose: smoke test for `test-ww_mutex` kernel module.

Important symbols/configuration: skip code `4`; checks availability with `modprobe -n`, then loads and unloads module, printing `ok` or `[FAIL]`.

Dependencies: `/sbin/modprobe`, root/module-loading capability.

Integration role: validates that the in-kernel ww_mutex API selftest module can initialize and tear down successfully.

Risks: only exercises module load/unload path; no inspection of internal results beyond modprobe exit status.

Study notes: good example of module-backed selftest delegation where kernel module side contains the real assertions.

## `sources/bpf-next/tools/testing/selftests/lsm/Makefile`
Purpose: build rules for three LSM syscall selftests with shared helper object.

Important symbols/configuration: `CFLAGS += -Wall -O2 $(KHDR_INCLUDES)`; `LOCAL_HDRS += common.h`; `TEST_GEN_PROGS` lists `lsm_get_self_attr_test`, `lsm_list_modules_test`, `lsm_set_self_attr_test`; explicit dependencies add `common.c`; `EXTRA_CLEAN` removes `common.o`.

Dependencies: `../lib.mk`, installed kernel headers with `linux/lsm.h`.

Integration role: compiles standalone harness binaries covering new LSM syscalls.

Risks: comment requires prior `headers_install`; stale headers would break syscall/constant alignment.

Study notes: explicit per-target dependencies ensure shared helper recompilation without hand-written linker rules.

## `sources/bpf-next/tools/testing/selftests/lsm/common.c`
Purpose: helper implementation for reading proc/sysfs LSM state and estimating how many LSMs support proc attr interfaces.

Important symbols/configuration: `read_proc_attr()`, `read_sysfs_lsms()`, `attr_lsm_count()`; `PROCATTR` base path.

Dependencies: `/proc/self/attr/*`, `/sys/kernel/security/lsm`, libc allocation and file IO.

Integration role: provides oracle data to compare against syscall outputs in tests.

Risks: `attr_lsm_count()` leaks `names` buffer; substring counting is simplistic and limited to `selinux`, `smack`, `apparmor`; proc attr files may be absent or semantics may differ by kernel config.

Study notes: tests are intentionally grounded in user-visible proc/sysfs surfaces instead of hardcoding an expected module list.

## `sources/bpf-next/tools/testing/selftests/lsm/common.h`
Purpose: header exposing direct syscall wrappers and helper prototypes for LSM selftests.

Important symbols/configuration: inline wrappers for `lsm_get_self_attr`, `lsm_set_self_attr`, `lsm_list_modules` using `syscall(__NR_...)`; helper declarations.

Dependencies: kernel syscall numbers/macros must already be available via included headers.

Integration role: isolates compatibility wrappers so test files can call new syscalls even if libc lacks wrappers.

Risks: no direct include of `<sys/syscall.h>` here, so successful compilation relies on transitive includes in consumers.

Study notes: `#ifndef lsm_get_self_attr` style guards are meant to coexist with future libc-provided wrappers.

## `sources/bpf-next/tools/testing/selftests/lsm/lsm_get_self_attr_test.c`
Purpose: kselftest coverage for `lsm_get_self_attr()` argument validation and returned context content.

Important symbols/configuration: `next_ctx()` advances variable-length `struct lsm_ctx`; tests validate null pointers, too-small buffer, invalid flags/attrs, `LSM_FLAG_SINGLE` semantics, and compare returned contexts against `/proc/self/attr/*` data.

Dependencies: syscall wrappers from `common.h`, `linux/lsm.h`, kselftest harness, helper functions `read_proc_attr()` and `attr_lsm_count()`.

Integration role: primary behavioral test for multi-context LSM attribute retrieval ABI.

Risks: assumes returned context ordering matches `lsm_list_modules()`/proc attr expectations; comparisons against proc attr are partial because some attrs may be unset or unsupported.

Study notes: count expectations are built dynamically from `lsm_list_modules()` IDs, avoiding hardcoding a specific stack.

## `sources/bpf-next/tools/testing/selftests/lsm/lsm_list_modules_test.c`
Purpose: validates `lsm_list_modules()` syscall error handling and ordering/content against `/sys/kernel/security/lsm`.

Important symbols/configuration: tests for null size, null ids, undersized buffer, invalid flags, and `correct_lsm_list_modules`; switch maps numeric `LSM_ID_*` values to expected sysfs names.

Dependencies: `linux/lsm.h`, common syscall wrapper/helpers, kselftest harness.

Integration role: checks the module enumeration ABI that other LSM syscall tests depend on.

Risks: mapping table only covers IDs visible in this file; unknown future IDs become `"INVALID"` and would fail comparison even if kernel behavior is correct but newer than test.

Study notes: comparison uses advancing `cp` through the NUL/newline-separated sysfs string order, so order is part of the ABI expectation here.

## `sources/bpf-next/tools/testing/selftests/lsm/lsm_set_self_attr_test.c`
Purpose: negative-path coverage for `lsm_set_self_attr()`.

Important symbols/configuration: tests null context, too-small size, nonzero/invalid flags, and invalid attribute bit combinations; preloads a current context when attr-capable LSMs exist.

Dependencies: `common.h` wrappers, `lsm_get_self_attr()` as setup step, kselftest harness.

Integration role: narrower companion to get/list tests, focusing on syscall argument validation rather than successful mutation.

Risks: does not assert exact errno values in most cases; no positive-path setting test, likely because setting labels safely is environment-dependent.

Study notes: useful mostly as ABI guardrail coverage, not policy-behavior coverage.

## `sources/bpf-next/tools/testing/selftests/media_tests/Makefile`
Purpose: build rules for manual media controller/V4L2 stress tools.

Important symbols/configuration: `CFLAGS += -I../ $(KHDR_INCLUDES)`; `TEST_GEN_PROGS := media_device_test media_device_open video_device_test`.

Dependencies: `../lib.mk`, kernel media headers.

Integration role: compiles standalone binaries, but comments in source indicate they are not intended for automatic kselftest runs.

Risks: no shell wrappers or hardware detection; binaries may build cleanly but be unusable without real devices/root.

Study notes: this subtree is more like operator-driven diagnostic utilities than CI-grade selftests.

## `sources/bpf-next/tools/testing/selftests/media_tests/bind_unbind_sample.sh`
Purpose: commented sample loop for repeatedly unbinding/rebinding a USB media driver.

Important symbols/configuration: example uses `uvcvideo` and device `1-5:1.0`.

Dependencies: `/sys/bus/usb/drivers/.../bind` and `/unbind`, bash.

Integration role: documentation/example script for manual race/stability testing alongside the compiled media tools.

Risks: hardcoded sample IDs; as provided it does nothing unless edited.

Study notes: not an executable test, just a template.

## `sources/bpf-next/tools/testing/selftests/media_tests/media_dev_allocator.sh`
Purpose: manual script to test media device allocator behavior during coordinated media/audio driver unbind/bind operations.

Important symbols/configuration: takes media driver and audio driver names as `$1`/`$2`; derives device IDs from sysfs globbing; performs three bind/unbind sequences while listing `/dev/media*`.

Dependencies: USB driver sysfs layout, bash, root permissions.

Integration role: manual regression script for device node lifetime and allocator behavior when composite USB functions appear/disappear.

Risks: highly environment-specific glob assumptions (`* -*`, `*-*.1`); no error handling; stateful operations can disrupt real hardware.

Study notes: useful to understand expected `/dev/media*` persistence semantics when one of multiple related functions is removed.

## `sources/bpf-next/tools/testing/selftests/media_tests/media_device_open.c`
Purpose: one-shot media controller open/ioctl test.

Important symbols/configuration: `-d /dev/mediaX` CLI; opens device, issues `MEDIA_IOC_DEVICE_INFO`, prints `model` and `driver`.

Dependencies: `linux/media.h`, root requirement enforced via `getuid()` and `ksft_exit_skip()`.

Integration role: simplest userspace reproducer for device-open and info-query paths, intended to be looped externally during bind/unbind stress.

Risks: `media_device` buffer is uninitialized if `-d` omitted despite `argc >= 2`; does not close fd explicitly before exit; exits with `-1` rather than kselftest codes on many failures.

Study notes: more diagnostic utility than structured pass/fail selftest.

## `sources/bpf-next/tools/testing/selftests/media_tests/media_device_test.c`
Purpose: long-running loop over `MEDIA_IOC_DEVICE_INFO` to catch use-after-free/Oops during hot-unplug/unbind.

Important symbols/configuration: random iteration count via `rand()`, 10-second sleep per iteration, same `-d` handling as open tool.

Dependencies: media controller ioctl ABI, root access, human observation of `dmesg`.

Integration role: soak/stress harness for manual hardware removal testing.

Risks: runtime length is unbounded in practice because `rand()` may be huge; minimal structured assertion logic; same uninitialized path risk if `-d` not supplied correctly.

Study notes: intended to pair with KaSan and manual device removal.

## `sources/bpf-next/tools/testing/selftests/media_tests/open_loop_test.sh`
Purpose: infinite wrapper around `media_device_open` for repeated single-shot open/info checks.

Important symbols/configuration: targets `/dev/media$1`, prints loop count and captured command output.

Dependencies: local `./media_device_open`, bash.

Integration role: convenience script for manual stress testing while rebinding devices.

Risks: no termination or validation; path argument is positional and unchecked.

Study notes: pairs naturally with `bind_unbind_sample.sh`.

## `sources/bpf-next/tools/testing/selftests/media_tests/video_device_test.c`
Purpose: manual V4L2 device stress test covering priority ioctls plus repeated capability/tuner queries.

Important symbols/configuration: `priority_test()` exercises `VIDIOC_G_PRIORITY`/`VIDIOC_S_PRIORITY`; `loop_test()` repeatedly issues `VIDIOC_QUERYCAP` and `VIDIOC_G_TUNER`; CLI expects `-d /dev/videoX`.

Dependencies: `linux/videodev2.h`, writable video node, real device support for tested ioctls.

Integration role: manual hot-unplug regression tool for V4L2 drivers.

Risks: no root check unlike media controller tools; tuner ioctl will legitimately fail on many devices; random iteration count can be very large.

Study notes: priority restoration in cleanup is a notable attempt to avoid leaving device state altered.

## `sources/bpf-next/tools/testing/selftests/membarrier/Makefile`
Purpose: build two membarrier syscall test binaries.

Important symbols/configuration: `CFLAGS += -g $(KHDR_INCLUDES)`, `LDLIBS += -lpthread`, `TEST_GEN_PROGS := membarrier_test_single_thread membarrier_test_multi_thread`.

Dependencies: `../lib.mk`, pthreads, kernel membarrier headers.

Integration role: shared header plus two small frontends for single-threaded and multi-threaded membarrier coverage.

Risks: plan counts in binaries must stay aligned with helper behavior.

Study notes: almost all logic lives in the shared header implementation.

## `sources/bpf-next/tools/testing/selftests/membarrier/membarrier_test_impl.h`
Purpose: shared inline test implementation for membarrier syscall coverage.

Important symbols/configuration: `sys_membarrier()`, `registrations` accumulator, helpers for invalid command/flags, global/private expedited variants, registration queries, and `test_membarrier_query()/fail()/success()`.

Dependencies: `linux/membarrier.h`, raw syscall ABI, kselftest result/exit helpers.

Integration role: centralizes actual test logic used by both single-threaded and multi-threaded binaries.

Risks: `test_membarrier_private_expedited_sync_core_success()` uses `MEMBARRIER_CMD_PRIVATE_EXPEDITED` instead of `_SYNC_CORE`, which looks suspicious and may under-test the intended command; helper plan counts depend on queried feature bits.

Study notes: `registrations` is tracked in userspace and compared against `MEMBARRIER_CMD_GET_REGISTRATIONS`, so tests assert kernel bookkeeping explicitly.

## `sources/bpf-next/tools/testing/selftests/membarrier/membarrier_test_multi_thread.c`
Purpose: multi-threaded driver for membarrier tests.

Important symbols/configuration: one helper thread synchronized via mutex/condvars; `ksft_set_plan(16)`; `test_mt_membarrier()` waits for thread readiness, then runs shared fail/success helpers before signaling exit.

Dependencies: pthreads and shared helper header.

Integration role: verifies membarrier behavior in a process with more than one thread, which is the relevant scenario for many expedited barriers.

Risks: plan count assumes optional sync-core path plus invoked helpers line up; unused variable `i` in `test_mt_membarrier()` is harmless noise.

Study notes: thread does no work beyond existence/synchronization; the test is about process topology, not concurrent memory mutation.

## `sources/bpf-next/tools/testing/selftests/membarrier/membarrier_test_single_thread.c`
Purpose: single-threaded driver for membarrier tests.

Important symbols/configuration: `ksft_set_plan(18)`; explicitly checks registrations before and after full test sequence.

Dependencies: shared helper header and kselftest.

Integration role: baseline ABI coverage without threading complications.

Risks: as above, plan count depends on feature-dependent helper output.

Study notes: comparing registrations before/after confirms that successful registration commands persist across the process lifetime.

## `sources/bpf-next/tools/testing/selftests/memfd/Makefile`
Purpose: build memfd syscall/sealing tests and FUSE-backed race tools.

Important symbols/configuration: `_FILE_OFFSET_BITS=64`, `TEST_GEN_PROGS := memfd_test`, `TEST_PROGS := run_fuse_test.sh run_hugetlbfs_test.sh`, `TEST_GEN_FILES := fuse_test fuse_mnt`; optional FUSE compiler/linker flags via `pkg-config`.

Dependencies: `../lib.mk`, FUSE development headers/libs.

Integration role: compiles both the main ABI test binary and support programs/scripts for special race scenarios.

Risks: fallback FUSE include/lib paths may not match distro layout; FUSE support is optional but build assumes some form is available.

Study notes: `fuse_mnt` and `fuse_test` are treated as generated files rather than standard `TEST_GEN_PROGS`.

## `sources/bpf-next/tools/testing/selftests/memfd/common.c`
Purpose: shared memfd helpers for hugepage-aware tests.

Important symbols/configuration: global `hugetlbfs_test`; `default_huge_page_size()` parses `/proc/meminfo`; `sys_memfd_create()` optionally ORs `MFD_HUGETLB` before raw syscall.

Dependencies: `/proc/meminfo`, `linux/memfd.h`, raw syscall ABI.

Integration role: central toggle for running the same memfd tests against anonymous memfd and hugetlb-backed memfd.

Risks: parsing relies on exact `"Hugepagesize:"` formatting; global mutable `hugetlbfs_test` affects all callers process-wide.

Study notes: tiny file, but it is the switch that lets `memfd_test` and `fuse_test` reuse logic for hugetlb mode.

## `sources/bpf-next/tools/testing/selftests/memfd/common.h`
Purpose: declarations for shared memfd helpers.

Important symbols/configuration: extern `hugetlbfs_test`, prototypes for hugepage size detection and raw memfd creation.

Dependencies: none beyond consumers.

Integration role: keeps test binaries aligned on shared hugetlb mode semantics.

Risks: no include guards with SPDX header or comments, but guard exists (`COMMON_H_`).

Study notes: intentionally minimal.

## `sources/bpf-next/tools/testing/selftests/memfd/fuse_mnt.c`
Purpose: tiny FUSE filesystem exporting one delayed read-only file `/memfd` for GUP/race testing.

Important symbols/configuration: `memfd_content`, `memfd_path`; FUSE ops `getattr`, `readdir`, `open`, `read`; `fi->direct_io = 1`; `sleep(1)` in every read.

Dependencies: FUSE 2.6 API.

Integration role: creates a deterministic direct-IO read source that pins destination pages long enough for sealing race tests.

Risks: intentionally slow and single-file; any FUSE API/version drift would break it.

Study notes: the one-second read delay is the core mechanism enabling `get_user_pages()` race windows in `fuse_test.c`.

## `sources/bpf-next/tools/testing/selftests/memfd/fuse_test.c`
Purpose: targeted race test between memfd sealing (`F_SEAL_WRITE`) and in-flight pinned writes caused by reading from delayed FUSE into a memfd mapping.

Important symbols/configuration: memfd helpers `mfd_assert_*`, global `global_mfd/global_p`, `sealing_thread_fn()` using `clone(CLONE_FILES|CLONE_FS|CLONE_VM)` to race sealing, `mfd_busy_add_seals()` expecting `EBUSY`, and final zero/nonzero-content checks.

Dependencies: memfd syscall/seals ABI, FUSE mount created externally, `clone`, `mmap`, `read`, hugetlb mode via shared helpers.

Integration role: regression coverage for GUP-pinning interactions with memfd sealing.

Risks: timing-sensitive by design; comments acknowledge future kernels may legitimately allow the first seal attempt to succeed; stack allocated for `clone()` is leaked.

Study notes: `was_sealed` records whether sealing had already happened by read completion, and final content expectations branch on that to tolerate future kernel strategies.

## `sources/bpf-next/tools/testing/selftests/memfd/memfd_test.c`
Purpose: broad memfd ABI and semantics test suite covering creation flags, sealing, exec/noexec modes, sysctl inheritance, sharing behavior, and hugetlb variants.

Important symbols/configuration: many `mfd_assert_*`/`mfd_fail_*` helpers; custom `F_SEAL_EXEC`, `F_WX_SEALS`, `MFD_NOEXEC_SEAL`; sysctl helpers for `/proc/sys/vm/memfd_noexec`; namespace/thread helpers via `clone()` and SysV semaphores; major test groups include `test_create`, `test_basic`, seal variants, exec/noexec, sysctl simple/nested, and share tests via dup/mmap/open/fork.

Dependencies: raw memfd syscall, seals via `fcntl`, `mmap`, `fallocate`, pid namespaces, SysV semaphores, optional hugetlb mode.

Integration role: primary exhaustive userspace validation for memfd behavior, especially newer exec/noexec policy and inheritance semantics.

Risks: some checks appear wrong or fragile, notably `mfd_fail_write()` compares `write()` return value to `-EPERM` instead of checking `-1`/`errno`; several helpers abort immediately rather than emitting structured kselftest counts; namespace/sysctl tests require kernel support and significant privilege.

Study notes: this file documents expected semantics exceptionally well through test decomposition, especially around `memfd_noexec` effective policy across nested PID namespaces.

## `sources/bpf-next/tools/testing/selftests/memfd/run_fuse_test.sh`
Purpose: convenience wrapper to mount the FUSE test FS, run `fuse_test`, and unmount/cleanup.

Important symbols/configuration: ensures `./mnt` is absent, `set -e`, runs `./fuse_mnt ./mnt` then `./fuse_test ./mnt/memfd $@`.

Dependencies: `fusermount`, local compiled helpers, FUSE runtime.

Integration role: operator-facing entrypoint for the GUP/seal race test.

Risks: assumes foreground/background behavior of `fuse_mnt` works as expected; little error recovery beyond `set -e`.

Study notes: passes through extra args, used by hugetlb wrapper to run the race in hugetlb mode.

## `sources/bpf-next/tools/testing/selftests/memfd/run_hugetlbfs_test.sh`
Purpose: prepares huge pages, runs memfd tests in hugetlb mode, and restores hugepage counts.

Important symbols/configuration: requires `hpages_test=8`; reads `HugePages_Free`, possibly adjusts `/proc/sys/vm/nr_hugepages`, runs `./memfd_test hugetlbfs` and `./run_fuse_test.sh hugetlbfs`.

Dependencies: root access, `/proc/meminfo`, `/proc/sys/vm/nr_hugepages`.

Integration role: orchestration wrapper for hugetlb-backed variants of both main memfd tests and FUSE race test.

Risks: error message prints `$needpgs`, which is undefined and likely meant `$hpages_needed`; mutates global hugepage pool; assumes page allocation can be restored cleanly.

Study notes: this wrapper is the bridge from generic tests to hugetlb-backed execution.

## `sources/bpf-next/tools/testing/selftests/memory-hotplug/Makefile`
Purpose: register memory hotplug shell test and a manual full-test target.

Important symbols/configuration: `TEST_PROGS := mem-on-off-test.sh`; `run_full_test` invokes script with `-r 10`.

Dependencies: `../lib.mk`, bash.

Integration role: shell-only selftest packaging for memory online/offline coverage.

Risks: `clean:` is empty; full-test target bypasses kselftest harness conventions and prints its own `[PASS]/[FAIL]`.

Study notes: default test scope for packaged runs is delegated to script defaults.

## `sources/bpf-next/tools/testing/selftests/memory-hotplug/mem-on-off-test.sh`
Purpose: end-to-end shell test for memory hotplug online/offline operations and notifier error injection.

Important symbols/configuration: discovers hotpluggable memory blocks via sysfs; helpers for state transitions and expected success/failure; CLI options `-e`, `-p`, `-r`; extra test phase loads `memory-notifier-error-inject` and writes debugfs action error codes.

Dependencies: sysfs memory hotplug interface, debugfs notifier-error-inject module, root privileges, `modprobe`, `bc`.

Integration role: functional/system test for both normal memory block transitions and rollback behavior when notifiers inject failures.

Risks: heavily environment-dependent; random selection in notifier tests can make coverage non-deterministic; shell quoting/globbing is loose; online/offline actions mutate live system memory state.

Study notes: useful map of user-visible kernel interfaces for memory hotplug: `/sys/devices/system/memory/*/state`, `removable`, and notifier debugfs controls.

## `sources/bpf-next/tools/testing/selftests/mincore/Makefile`
Purpose: build the mincore selftest binary.

Important symbols/configuration: `CFLAGS += -Wall`; `TEST_GEN_PROGS := mincore_selftest`.

Dependencies: `../lib.mk`.

Integration role: straightforward packaging of a single harness binary.

Risks: none notable.

Study notes: test complexity is entirely in the C file.

## `sources/bpf-next/tools/testing/selftests/mincore/mincore_selftest.c`
Purpose: kselftest suite for `mincore()` API errors and residency behavior on anonymous, hugepage, file-backed, and tmpfs mappings.

Important symbols/configuration: `FILE_SIZE` 4 MiB; tests `basic_interface`, `check_anonymous_locked_pages`, `check_huge_pages`, `check_file_mmap`, `check_tmpfs_mmap`; uses `O_TMPFILE`, `fallocate`, `madvise(MADV_DONTNEED)`.

Dependencies: `mincore`, `mlock/munlock`, hugepage support, tmpfs `/dev/shm`, kselftest harness.

Integration role: validates both documented userspace API behavior and practical residency semantics including readahead observation.

Risks: readahead assertions are intentionally loose but still depend on environment; hugepage test skips on `ENOMEM`/`EINVAL`; file-backed test depends on filesystem support for `O_TMPFILE` and `fallocate`.

Study notes: vector semantics are treated as exact `0/1` values, which is fine here because only low bit matters and test uses freshly zeroed buffers.

## `sources/bpf-next/tools/testing/selftests/mm/Makefile`
Purpose: large build matrix for MM selftests, including architecture-conditional binaries, wrappers, generated config probes, and optional modules/libs.

Important symbols/configuration: suppresses builtin rules, sets global `CFLAGS/LDLIBS`, enumerates extensive `TEST_GEN_FILES`, `TEST_PROGS`, and `TEST_FILES`; probes `ARCH`, `CAN_BUILD_I386`, `CAN_BUILD_X86_64`, `CAN_BUILD_WITH_NOPIE`; generates `local_config.mk`/`local_config.h` via `check_config.sh`; conditionally warns on missing liburing or `Module.symvers`.

Dependencies: kernel tree layout, `../x86/check_cc.sh`, liburing optionally, libnuma/libcap for some binaries, `../lib.mk`.

Integration role: central build orchestrator for the MM selftest suite, including multilib x86 variants and config-dependent coverage.

Risks: many conditional branches make coverage sensitive to build host capabilities; comments warn against invoking partial make targets due to target-specific linker flags.

Study notes: this file is important for understanding which MM tests are CI-visible versus manual wrappers and how optional library support prunes coverage.

## `sources/bpf-next/tools/testing/selftests/mm/charge_reserved_hugetlb.sh`
Purpose: hugetlb cgroup charging test for reservation vs fault accounting across cgroup v1/v2, mapping modes, populate/write options, and multi-cgroup scenarios.

Important symbols/configuration: chooses accounting filenames based on `-cgroup-v2`; helpers `setup_cgroup`, `wait_for_*`, `write_hugetlbfs_and_get_usage`, `run_test`, `run_multiple_cgroup_test`; uses external `write_hugetlb_memory.sh`; loops over `populate`, `method`, `private`, `reserve`.

Dependencies: root, hugetlbfs mount, cgroup hugetlb controller, `/proc/sys/vm/nr_hugepages`, bash arithmetic, external helper script.

Integration role: system-level accounting validation for reserved hugepage charge behavior under different access methods.

Risks: mutates global cgroup and hugepage state; script currently has a `continue` inside the main nested loop that makes later test blocks unreachable; relies on asynchronous process log polling with `"DONE"` sentinel.

Study notes: the file encodes the intended accounting model explicitly: reservation usage and fault usage are tracked separately and compared before/after operations.

## `sources/bpf-next/tools/testing/selftests/mm/check_config.sh`
Purpose: compile-time probe for liburing and generation of matching C/Make include fragments.

Important symbols/configuration: writes `local_config.h` and `local_config.mk`; test source includes `<liburing.h>` and compiles with `$CC $CFLAGS`.

Dependencies: compiler toolchain, liburing headers.

Integration role: lets MM tests like `cow.c` optionally compile/run io_uring-specific cases without hard dependency.

Risks: only compile-probes headers/object generation, not final link success; uses temp files in cwd.

Study notes: very small but crucial for conditional compilation of io_uring coverage.

## `sources/bpf-next/tools/testing/selftests/mm/compaction_test.c`
Purpose: regression test for compaction of unevictable pages by fragmenting memory with many `MAP_LOCKED` mappings, then requesting hugepages and checking how much can be allocated.

Important symbols/configuration: `MAP_SIZE_MB=100`; `prereq()` checks `/proc/sys/vm/compact_unevictable_allowed`; `set_zero_hugepages()`, `check_compaction()`, `read_memory_info()` via shell commands.

Dependencies: root, `/proc/sys/vm/nr_hugepages`, `/proc/meminfo`, `RLIMIT_MEMLOCK`, kselftest.

Integration role: coarse end-to-end effectiveness test for compaction behavior visible via hugepage allocation success.

Risks: environment-invasive and memory-heavy; cleanup/restoration relies on writing old hugepage count back; linked-list cleanup loop looks buggy because it advances `entry` twice and leaks nodes.

Study notes: pass criterion is `compaction_index <= 3`, meaning at least about one-third of 80% free memory becomes hugepages after fragmentation.

## `sources/bpf-next/tools/testing/selftests/mm/cow.c`
Purpose: extensive MM regression suite for COW correctness under fork, THP, hugetlb, vmsplice, io_uring fixed buffers, and longterm GUP pins.

Important symbols/configuration: dynamic environment discovery (`pagesize`, `pmdsize`, THP/hugetlb sizes, huge zeropage, `gup_test`); synchronization via `comm_pipes`; major test families `anon_test_cases`, `anon_thp_test_cases`, `non_anon_test_cases`; runners for base pages, swapped pages, THP variants, hugetlb, zeropage, memfd, tmpfile; helper APIs from `vm_util.h` and `thp_settings.h`.

Dependencies: `/proc/self/pagemap`, debugfs `gup_test`, THP settings interfaces, optional liburing, memfd, vmsplice, `MADV_COLLAPSE`, hugetlb support.

Integration role: high-value MM selftest that encodes many subtle exclusivity/unsharing invariants across multiple page types and pinning mechanisms.

Risks: highly feature- and config-dependent; some cases intentionally `XFAIL` for hugetlb/vmsplice; success depends on nuanced kernel behaviors like swap availability and THP collapse support.

Study notes: best file in this group for understanding modern kernel COW correctness surface area; its structure separates “how to create a page state” from “what invariant to check.”

## `sources/bpf-next/tools/testing/selftests/mm/droppable.c`
Purpose: one-test program validating `MAP_DROPPABLE` semantics under memory pressure.

Important symbols/configuration: allocates 128 MiB anonymous droppable mapping, fills/checks each page, forks child that continuously allocates memory until parent observes at least one dropped zeroed page, then reports pass.

Dependencies: `MAP_DROPPABLE` kernel support, `fork`, memory pressure from child allocations, kselftest.

Integration role: simple functional test for a newer mapping flag’s reclaim/drop behavior.

Risks: uses `assert()` heavily instead of structured failure reporting; child loops forever until killed; assumes dropped pages read back as zero.

Study notes: it does not try to measure how much is dropped, only that drop eventually occurs under pressure.

## `sources/bpf-next/tools/testing/selftests/mm/folio_split_race_test.c`
Purpose: race test for shmem THP folio splitting during hole punching versus concurrent readers validating page contents.

Important symbols/configuration: `FILE_SIZE` spans `NR_PMD_PAGE` hugepages; pages are initialized with `FILL_BYTE` plus embedded index; `NUM_READER_THREADS=16`; `run_iteration()` creates shared anonymous mapping with `MADV_HUGEPAGE`, checks for huge shmem, spawns readers, punches holes via `MADV_REMOVE`, then reports any corruption.

Dependencies: THP/shmem support, `vm_util.h` helper `check_huge_shmem()`, `thp_settings.h`, pthreads, root for THP settings manipulation.

Integration role: targeted regression for a specific MM race between `folio_split()` and `filemap_get_entry()`.

Risks: race tests are inherently probabilistic; `MADV_REMOVE` over anonymous `MAP_SHARED|MAP_ANONYMOUS` shmem-backed mapping depends on kernel support; any detected mismatch is treated as corruption, but test intentionally skips punched ranges.

Study notes: cleanup is careful: THP settings are restored via `atexit` and signal handlers, which matters for system-wide shmem THP state.
