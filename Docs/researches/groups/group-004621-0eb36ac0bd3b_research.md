## `sources/bpf-next/tools/testing/selftests/iommu/iommufd.c`
- Purpose: main `iommufd` selftest suite for `/dev/iommu`, exercising object lifecycle, IOAS mapping/unmapping, HW pagetable allocation, nested paging, dirty tracking, VFIO compatibility, vIOMMU/vdevice paths, PASID attach/replace/detach, and access/pinning behavior.
- Important symbols: global setup via constructor `setup_sizes()`, fixtures `iommufd`, `change_process`, `iommufd_ioas`, `iommufd_mock_domain`, `iommufd_dirty_tracking`, `vfio_compat_mock_domain`, `iommufd_viommu`, `iommufd_device_pasid`; helpers `drop_cap_ipc_lock()`, `get_vm_pinned()`, `check_access_rw()`, `check_vfio_info_cap_chain()`.
- Dependencies/config: relies heavily on `iommufd_utils.h` wrappers, `linux/vfio.h`, kselftest harness macros, `/dev/iommu`, `/proc/*/status`, memfd mappings, huge pages (`MAP_HUGETLB`), `eventfd`, `fork`, and selftest-only ioctl opcodes from `iommufd_test.h`.
- Integration role: acts as ABI coverage for many user/kernel interfaces in the IOMMUFD subsystem, including VFIO-compat ioctls and selftest-only mock-device plumbing used to simulate devices, faults, invalidations, vIOMMU queues/events, and PASID-aware attachments.
- Risks: broad reliance on environment privileges and kernel config; many tests require root, hugepage support, or selftest mock facilities. `get_proc_status_value()` mixes `fgets()` with `fscanf(fp, ...)` on the same stream and may parse the wrong line, so accounting assertions are fragile. Many tests intentionally depend on kernel-side state transitions and exact errno behavior.
- Study notes: read by feature cluster, not linearly: command ABI validation first (`cmd_*`, `global_options`), then IOAS mapping/copy/range logic, then access pin/RW paths, then mock-domain/HWPT/nested invalidation, then dirty tracking, VFIO compat, vIOMMU, and PASID flows.

## `sources/bpf-next/tools/testing/selftests/iommu/iommufd_fail_nth.c`
- Purpose: failure-injection “kernel integrity” tests for IOMMUFD; sweeps allocator failure sites to look for WARN/OOPS/sanitizer splats during cleanup/error handling rather than functional correctness.
- Important symbols: constructor `setup_fault_injection()`, state machine `fail_nth_first()`, `fail_nth_next()`, `__fail_nth_enable()`, macro `TEST_FAIL_NTH`, fixture `basic_fail_nth`.
- Dependencies/config: requires debugfs fail injection knobs under `/sys/kernel/debug/fail*` and per-task `/proc/self/task/<pid>/fail-nth`; also depends on `iommufd_utils.h` and the same selftest mock ioctl interface as `iommufd.c`.
- Integration role: wraps normal ioctl sequences (IOAS map/copy/unmap, domain attach, access RW/pin, device/viommu/pasid flows) and reruns them with progressively injected allocation failures to validate unwind paths.
- Risks: hard-coded iteration cap `1000` may age badly as kernel call chains change; constructor permanently mutates system fault-injection settings for the process lifetime; test success assumes fault injection is present and operational.
- Study notes: the core abstraction is `TEST_FAIL_NTH`, which runs once cleanly, then repeatedly tears down/rebuilds the fixture while incrementing the fail index.

## `sources/bpf-next/tools/testing/selftests/iommu/iommufd_utils.h`
- Purpose: shared test utility layer wrapping IOMMUFD and selftest-specific ioctls with assert-style helpers and convenience macros.
- Important symbols: global buffers `buffer`, `mfd_buffer`, `BUFFER_SIZE`, `PAGE_SIZE`, `mfd`; mapping helpers `memfd_mmap()`, IOAS helpers `_test_ioctl_ioas_*`, mock-domain/HWPT/vIOMMU/PASID helpers, dirty-tracking helpers, `teardown_iommufd()`, and `EXPECT_ERRNO`.
- Dependencies/config: includes `kselftest_harness.h` plus `drivers/iommu/iommufd/iommufd_test.h`, so the header is tied to the in-tree selftest ABI and mock device protocol.
- Integration role: provides nearly all reusable test-side ABI shims used by `iommufd.c` and `iommufd_fail_nth.c`; it is effectively the userspace binding for the selftest-only IOMMUFD test driver.
- Risks: many helpers return raw `ioctl()` results rather than normalized `-errno`, so callers must know which convention applies. `_test_cmd_read_vevents()` computes `event = data + sizeof(*hdr)` inside a loop without indexing by `i`, so later entries appear to reuse the first payload. Header-level globals mean one translation unit gets its own state copy, which is intentional here but easy to misuse.
- Study notes: group helpers by protocol family: mock device/domain, IOAS map/unmap/file-map, access objects, dirty tracking, HWPT invalidation, VFIO-like fault queues, vIOMMU/vdevice/event queues, PASID operations.

## `sources/bpf-next/tools/testing/selftests/ipc/Makefile`
- Purpose: build rule for the `ipc` selftest subset.
- Important symbols/config: normalizes `ARCH`, sets x86-specific `CFLAGS` for 32/64-bit, appends `$(KHDR_INCLUDES)`, builds `TEST_GEN_PROGS := msgque`.
- Dependencies: includes shared `../lib.mk`.
- Integration role: ensures `msgque.c` is compiled with the right UAPI header include path and architecture defines used by selftests.
- Risks: architecture rewrite logic is shell/sed based and only special-cases x86.
- Study notes: minimal Makefile; all behavior is delegated to `lib.mk`.

## `sources/bpf-next/tools/testing/selftests/ipc/msgque.c`
- Purpose: SysV message queue preservation/restore test around queue ID reuse and message content integrity.
- Important symbols: `struct msg1`, `struct msgque_data`, helpers `fill_msgque()`, `dump_queue()`, `check_and_destroy_queue()`, `restore_queue()`.
- Dependencies/config: uses SysV IPC syscalls (`msgget`, `msgsnd`, `msgrcv`, `msgctl`), `/proc/sys/kernel/msg_next_id`, and low-level `kselftest.h` reporting.
- Integration role: validates that a queue can be dumped from kernel state, destroyed, recreated with the same ID, refilled, and revalidated.
- Risks: requires root; `dump_queue()` only scans kernel queue IDs `0..255`, so it assumes the target queue is discoverable in that small range. `restore_queue()` writes the next queue ID globally, which is system-wide state.
- Study notes: message payloads are copied with `MSG_COPY`, so this test depends on kernel support for that flag and skips on `ENOSYS`.

## `sources/bpf-next/tools/testing/selftests/ir/Makefile`
- Purpose: build/run rules for IR loopback selftests.
- Important symbols/config: `TEST_PROGS := ir_loopback.sh`, `TEST_GEN_PROGS_EXTENDED := ir_loopback`, `APIDIR := ../../../include/uapi`, `CFLAGS += -Wall -O2 -I$(APIDIR)`.
- Dependencies: shared `../lib.mk`.
- Integration role: builds the C loopback binary and installs the shell wrapper as the runnable selftest entrypoint.
- Risks: depends on UAPI headers being available at the expected relative path.
- Study notes: separation between wrapper script and compiled test is intentional because module setup happens in shell.

## `sources/bpf-next/tools/testing/selftests/ir/ir_loopback.c`
- Purpose: sends LIRC scancodes through `rc-loopback` and verifies decoded receive-side scancodes across multiple IR protocols.
- Important symbols: `protocols[]` table, `lirc_open()`, `TEST_SCANCODES`, per-protocol filtering for edge cases (`NECX`, `NEC32`, `RCMM32`, `RC6_MCE`).
- Dependencies/config: uses `linux/lirc.h`, `/sys/class/rc/<rcN>/protocols`, `/dev/lirc*`, `poll()`, and `kselftest.h`.
- Integration role: functional decoder/encoder loopback coverage for rc-core and lirc userspace ABI.
- Risks: uses a 1-second poll but does not check `poll()`’s return value before reading; failures are reported as test errors rather than hard aborts for individual scancodes. Decoder/device discovery assumes a `lirc*` child under `/sys/class/rc/<rcN>`.
- Study notes: the protocol table is the key artifact; each entry binds an rc protocol enum, human name, allowed random mask, and decoder sysfs string.

## `sources/bpf-next/tools/testing/selftests/ir/ir_loopback.sh`
- Purpose: shell wrapper that verifies prerequisites, loads `rc-loopback`, discovers the matching `rcN`, and runs the binary loopback test.
- Important symbols/config: root check, `/sbin/modprobe -q -n rc-loopback`, `RCDEV=$(grep ...)`, `ksft_skip=4`.
- Dependencies: `modprobe`, sysfs `uevent` files, compiled `./ir_loopback`.
- Integration role: prepares kernel module state that the C test depends on.
- Risks: assumes a single `rc-loopback` instance and simple `grep -o 'rc[0-9]\+'` extraction; exits with bare `exit` on module load failure, so shell exit code depends on prior status.
- Study notes: this file is the runnable entrypoint exposed by the Makefile; the C binary alone is not self-sufficient.

## `sources/bpf-next/tools/testing/selftests/kcmp/Makefile`
- Purpose: build rule for the `kcmp` selftest.
- Important symbols/config: `CFLAGS += $(KHDR_INCLUDES)`, `TEST_GEN_PROGS := kcmp_test`, `EXTRA_CLEAN := $(OUTPUT)/kcmp-test-file`.
- Dependencies: includes `../lib.mk`.
- Integration role: compiles the single binary and cleans up the temporary file used by the test.
- Risks: cleanup path uses hyphenated filename matching the runtime test artifact.
- Study notes: simple one-binary selftest packaging.

## `sources/bpf-next/tools/testing/selftests/kcmp/kcmp_test.c`
- Purpose: exercises the `kcmp(2)` syscall for file, files table, VM, FS, signal handler, IO, SysV sem, invalid type, and epoll target comparisons.
- Important symbols: `sys_kcmp()`, `duped_num`, child-side TAP reporting with `ksft_set_plan(3)`, `struct kcmp_epoll_slot`.
- Dependencies/config: raw syscall via `__NR_kcmp`, `linux/kcmp.h`, `epoll`, `pipe`, `fork`, and `kselftest.h`.
- Integration role: ABI sanity test for `kcmp`, including the less common `KCMP_EPOLL_TFD` comparison path.
- Risks: parent does not propagate child result into its own exit path and just returns `0` after `waitpid()`, so harness success depends on child TAP output rather than parent exit semantics. `waitpid(pid2, &status, P_ALL)` uses `P_ALL` as flags, which is unusual/nonzero and worth scrutiny.
- Study notes: the actual assertions all happen in the child; the parent mainly sets up shared state.

## `sources/bpf-next/tools/testing/selftests/kexec/Makefile`
- Purpose: conditional build/run rules for kexec-related selftests.
- Important symbols/config: filters supported arch set to `x86` and `ppc64le`, enables shell tests `test_kexec_load.sh` and `test_kexec_file_load.sh`, conditionally adds `test_kexec_jump.sh` and binary `test_kexec_jump` only for 64-bit x86.
- Dependencies: `../../../scripts/Makefile.arch`, `../lib.mk`.
- Integration role: gates test availability on architecture and bitness.
- Risks: entire directory is inert on unsupported architectures because `include ../lib.mk` sits inside the architecture guard.
- Study notes: `ARCH_PROCESSED` normalization is central to understanding which tests exist.

## `sources/bpf-next/tools/testing/selftests/kexec/kexec_common_lib.sh`
- Purpose: shared shell library for kexec selftests covering logging, root checks, kernel-config discovery, secure boot detection, securityfs/IMA policy inspection, and common exit semantics.
- Important symbols: `log_*`, `get_kconfig()`, `kconfig_enabled()`, `get_secureboot_mode()`, `check_ima_policy()`, `mount_securityfs()`, globals `IKCONFIG`, `KERNEL_IMAGE`, `SECURITYFS`.
- Dependencies/config: `/proc/config.gz`, `/lib/modules/.../config`, `extract-ikconfig`, `configs.ko`, EFI vars, powerpc device tree secure boot flag, `securityfs`, and IMA policy file.
- Integration role: abstracts environment discovery so individual kexec tests can focus on pass/fail logic around signature enforcement.
- Risks: many probes mutate system state (`modprobe configs`, mounting `securityfs`); string comparisons use `==` in `/bin/sh`, which assumes a shell with that extension. Temporary config path is fixed in `/tmp/config-$(uname -r)`.
- Study notes: `kconfig_enabled()` returns `1` when found and `0` otherwise, opposite of typical shell success conventions; callers consistently rely on `$?`.

## `sources/bpf-next/tools/testing/selftests/kexec/test_kexec_file_load.sh`
- Purpose: validates `kexec_file_load` behavior under combinations of secure boot, IMA policy, PE signature requirements, IMA xattr signatures, and appended module signatures.
- Important symbols: `is_ima_sig_required()`, `check_for_pesig()`, `check_for_imasig()`, `check_for_modsig()`, `kexec_file_load_test()`.
- Dependencies/config: sources `kexec_common_lib.sh`, requires `kexec`, `pesign`, `getfattr`, kernel config extraction, IMA policy readability, and `/boot/vmlinuz-$(uname -r)`.
- Integration role: policy-aware integration test for signed-kernel enforcement on the `kexec_file_load` syscall path.
- Risks: heavily environment-sensitive; several branches interpret failure messages heuristically by grepping command stderr. Missing helper tools cause SKIP rather than partial coverage.
- Study notes: the script distinguishes three signature channels: PE, IMA xattr, and appended modsig.

## `sources/bpf-next/tools/testing/selftests/kexec/test_kexec_jump.c`
- Purpose: minimal userspace program to load a tiny in-memory “purgatory” payload with `KEXEC_PRESERVE_CONTEXT` and issue two `RB_KEXEC` reboots to validate kexec jump/return behavior.
- Important symbols: inline assembly labels `purgatory_start`, `purgatory_start_b`, `purgatory_end`; `struct kexec_segment segment`; syscalls `__NR_kexec_load`, `__NR_reboot`.
- Dependencies/config: x86_64 inline assembly, `linux/kexec.h`, `linux/reboot.h`.
- Integration role: executable used by `test_kexec_jump.sh` to check that the kernel can jump into and back from a preserved-context image.
- Risks: architecture-specific and extremely low-level; relies on debug exception handling via `int3`. No SPDX comment on the C file body header beyond the script set.
- Study notes: the payload alternates return addresses between two stubs by rewriting the stack slot at `8(%rsp)`.

## `sources/bpf-next/tools/testing/selftests/kexec/test_kexec_jump.sh`
- Purpose: wrapper for the kexec jump binary with environment gating around root, config presence, and secure-boot/IMA-arch-policy incompatibility.
- Important symbols/config: sources `kexec_common_lib.sh`, checks `CONFIG_KEXEC_JUMP`, `CONFIG_IMA_APPRAISE`, `CONFIG_IMA_ARCH_POLICY`, skips when secure boot and arch policy are both enabled.
- Dependencies: compiled `./test_kexec_jump`.
- Integration role: converts the raw binary into a selftest with proper skip/pass/fail policy.
- Risks: comments note that common failure mode is a kernel crash; userspace only reports if control returns.
- Study notes: success path is simple: run binary, interpret zero exit as pass.

## `sources/bpf-next/tools/testing/selftests/kexec/test_kexec_load.sh`
- Purpose: validates whether classic `kexec_load` is permitted or denied based on secure boot and IMA architecture policy.
- Important symbols/config: root check, `CONFIG_KEXEC`, `CONFIG_IMA_APPRAISE`, `CONFIG_IMA_ARCH_POLICY`, `kexec --load`, `kexec --unload`.
- Dependencies: `kexec` userspace tool and `kexec_common_lib.sh`.
- Integration role: basic enforcement check for the legacy syscall, complementary to the richer `kexec_file_load` test.
- Risks: outcome interpretation is intentionally narrow; it mostly checks the secure-boot + arch-policy combination.
- Study notes: unlike `test_kexec_file_load.sh`, this script does not inspect actual signatures.

## `sources/bpf-next/tools/testing/selftests/kho/arm64.conf`
- Purpose: arm64-specific configuration fragment for the KHO VM test.
- Important symbols/config: `QEMU_CMD`, serial console Kconfig additions for PL010/PL011, `KERNEL_IMAGE="Image"`, `KERNEL_CMDLINE="console=ttyAMA0"`.
- Dependencies: sourced by `vmtest.sh`.
- Integration role: parameterizes arm64 kernel build and QEMU launch details.
- Risks: assumes `qemu-system-aarch64 -M virt -cpu max` availability and a serial console on `ttyAMA0`.
- Study notes: this file contains no logic, only target-specific build/run knobs.

## `sources/bpf-next/tools/testing/selftests/kho/init.c`
- Purpose: static initramfs `/init` program for the KHO test VM; mounts `debugfs`/`proc`, reloads the embedded kernel image with `kexec_file_load`, and either `RB_KEXEC`s or falls back to reboot.
- Important symbols: `mount_filesystems()`, local `kexec_file_load()` wrapper, `kexec_load()`, `KERNEL_IMAGE "/kernel"`, `COMMAND_LINE_SIZE`.
- Dependencies/config: raw syscall `__NR_kexec_file_load`, `/proc/cmdline`, embedded `/kernel`, `linux/kexec.h`.
- Integration role: guest-side handoff driver used by `vmtest.sh` to exercise kernel handover inside QEMU.
- Risks: assumes `/proc/cmdline` ends with newline and blindly writes `cmdline[len - 1] = 0`; if read fills the buffer or format changes, behavior is brittle. No detailed diagnostics on failure.
- Study notes: success is judged externally by serial log content, not by this program’s stdout.

## `sources/bpf-next/tools/testing/selftests/kho/vmtest.sh`
- Purpose: end-to-end KHO VM harness that configures/builds a kernel, installs headers, builds a static initramfs with `init.c`, boots QEMU, and checks for `"KHO restore succeeded"` in serial output.
- Important symbols: `build_kernel()`, `mkinitrd()`, `run_qemu()`, `target_to_arch()`, sourced `ktap_helpers.sh`, target-specific `*.conf`.
- Dependencies/config: kernel source tree, build directory, `make`, `gen_init_cpio`, QEMU, static cross-compiler toolchain, Kconfig options `CONFIG_KEXEC_HANDOVER*`, `CONFIG_TEST_KEXEC_HANDOVER`, debug options.
- Integration role: full-system integration test for kernel handover, not just a unit test.
- Risks: assumes availability of KVM/HVF/TCG accelerators in QEMU command; `mkinitrd()` references `$build_dir/usr/gen_init_cpio` from function scope without a local parameter, relying on dynamic shell variable visibility from `main`.
- Study notes: the script deliberately embeds the just-built kernel inside the initrd, so the guest kexecs the same artifact it initially booted.

## `sources/bpf-next/tools/testing/selftests/kho/x86.conf`
- Purpose: x86-specific configuration fragment for KHO VM tests.
- Important symbols/config: `QEMU_CMD=qemu-system-x86_64`, serial Kconfig for `8250`, `KERNEL_IMAGE="bzImage"`, `KERNEL_CMDLINE="console=ttyS0"`.
- Dependencies: sourced by `vmtest.sh`.
- Integration role: supplies x86 build/boot parameters.
- Risks: assumes QEMU x86_64 and 8250 serial console support.
- Study notes: mirrors `arm64.conf` with x86-specific image and console choices.

## `sources/bpf-next/tools/testing/selftests/kmod/Makefile`
- Purpose: make integration for the kmod shell selftest.
- Important symbols/config: `all:` no-op, `TEST_PROGS := kmod.sh`, custom empty `clean:`.
- Dependencies: includes `../lib.mk`.
- Integration role: exposes a pure-shell selftest without building binaries.
- Risks: none beyond shell-script runtime dependencies.
- Study notes: the explicit no-op `all` avoids accidental execution of `run_tests`.

## `sources/bpf-next/tools/testing/selftests/kmod/kmod.sh`
- Purpose: stress and correctness test suite for the kernel module loader via a dedicated `test_kmod` driver and sysfs/proc knobs.
- Important symbols: large test registry `ALL_TESTS`, environment/default setup `allow_user_defaults()`, sysfs config writers `config_*`, result mapping `errno_name_to_val()`, individual tests `kmod_test_0001`..`0013`.
- Dependencies/config: requires root, `modprobe`, `kmod >= 20`, the `test_kmod` kernel module/sysfs directory, `/proc/sys/kernel/modprobe`, `/proc/modules`, `/sys/module/*/sections/*`, and optionally `capsh`.
- Integration role: orchestrates both `request_module()` and `get_fs_type()`-style autoload paths and visibility hardening checks through a purpose-built test driver.
- Risks: directly rewrites global kernel `modprobe` path and depends on restoring it via `trap`; many shell conditionals omit quoting. There is a visible syntax bug in `errno_val_to_name()` declaration: missing `{` after the function header would break parsing in a normal shell.
- Study notes: the core contract is sysfs-driven: configure a case, trigger it, read `test_result`, compare against expected errno.

## `sources/bpf-next/tools/testing/selftests/kselftest.h`
- Purpose: low-level C helper API for emitting TAP/KTAP-style kselftest results and managing pass/fail/skip counters.
- Important symbols: exit codes `KSFT_*`, counters `ksft_cnt`, planning/output functions `ksft_print_header()`, `ksft_set_plan()`, result reporters `ksft_test_result_*`, exit helpers `ksft_exit_*`, `ksft_finished()`, `ksft_min_kernel_version()`.
- Dependencies/config: standard C library headers; portable enough to be used by simple selftests that do not use the richer harness.
- Integration role: foundational reporting API used by many C selftests in this manifest (`msgque.c`, `ir_loopback.c`, `kcmp_test.c`).
- Risks: `ksft_print_dbg_msg()` forwards a `va_list` into `ksft_print_msg()` incorrectly instead of using a `v` variant, so debug output formatting is broken. Global static state is process-wide, which matters if code forks after buffered output.
- Study notes: counters distinguish pass/fail/xfail/xpass/skip/error, but many selftests only use pass/fail/skip.

## `sources/bpf-next/tools/testing/selftests/kselftest/ksft.py`
- Purpose: minimal Python implementation of KTAP-style helpers modeled after `kselftest.h`.
- Important symbols: `KSFT_PASS/FAIL/SKIP`, global counters `ksft_cnt`, `print_header()`, `set_plan()`, `test_result_*()`, `finished()`.
- Dependencies/config: pure Python stdlib only.
- Integration role: gives Python selftests a lightweight way to produce output compatible with the broader selftest harness.
- Risks: tracks only pass/fail/skip, not xfail/xpass/error; output totals hard-code those missing categories to zero.
- Study notes: state is module-global, so importing and reusing across multiple independent test suites in one process would need manual reset.

## `sources/bpf-next/tools/testing/selftests/kselftest/ktap_helpers.sh`
- Purpose: shell helpers for TAP version 13 / KTAP-style reporting, mirroring the C/Python helpers.
- Important symbols: counters `KTAP_CNT_*`, exit codes `KSFT_*`, `ktap_print_header()`, `ktap_set_plan()`, `ktap_test_pass/fail/skip/xfail`, `ktap_finished()`, `ktap_print_totals()`.
- Dependencies/config: plain POSIX-ish shell.
- Integration role: reused by shell-based harnesses such as `kho/vmtest.sh` and sourced by `runner.sh`.
- Risks: unquoted expansions in helper output are acceptable for simple descriptions but can mangle strings with whitespace/shell metacharacters.
- Study notes: this is the shell analogue of `kselftest.h`, with explicit support for `XFAIL` that `ksft.py` lacks.

## `sources/bpf-next/tools/testing/selftests/kselftest/module.sh`
- Purpose: generic wrapper to run a single kernel module selftest by `modprobe`/`modprobe -r` with standard pass/fail/skip messaging.
- Important symbols: `main()`, `parse_args()`, `assert_root()`, `assert_have_module()`, `run_module()`, `fail()`, `skip()`.
- Dependencies/config: `/sbin/modprobe`, root privileges, target module installed on the system.
- Integration role: lets module-based tests look like normal kselftests without each test duplicating boilerplate.
- Risks: root detection is `-w /dev`, which is a coarse heuristic rather than an explicit uid/capability check.
- Study notes: accepts extra words after module name and passes them as raw modprobe arguments.

## `sources/bpf-next/tools/testing/selftests/kselftest/prefix.pl`
- Purpose: streaming prefix filter that prepends `"# "` to every output line without line buffering delays.
- Important symbols: `STDOUT->autoflush(1)`, bytewise `sysread`, `needed` flag.
- Dependencies/config: Perl with `IO::Handle`.
- Integration role: used by `runner.sh` to prefix nested test output so it remains KTAP-comment-safe.
- Risks: byte-by-byte processing is simple and robust but inefficient for large output volumes.
- Study notes: this exists specifically because `sed` fallback is line-buffered and can lose interactivity.

## `sources/bpf-next/tools/testing/selftests/kselftest/runner.sh`
- Purpose: shared shell runner for executing one or many selftests under the common KTAP harness, including per-test settings, timeout control, optional network namespaces, and prefixed logging.
- Important symbols: `tap_prefix()`, `tap_timeout()`, `run_one()`, `run_many()`, `run_in_netns()`, environment knobs like `kselftest_default_timeout`, `per_test_logging`, `RUN_IN_NETNS`.
- Dependencies/config: requires `BASE_DIR` to be set before sourcing; optionally uses `/usr/bin/perl`, `/usr/bin/timeout`, `/usr/bin/stdbuf`, `ip netns`, per-directory `settings` files, and `ktap_helpers.sh`.
- Integration role: central execution harness for selftest binaries/scripts after build/install.
- Risks: heavy use of `eval` for per-test argument variable lookup; command construction is shell-string based. Namespace execution spawns subshells and manually replays counter updates, which is easy to drift if new exit classes are added.
- Study notes: the runner treats executable scripts, non-executable shebang scripts, and `ksft_runner.sh` wrappers as separate cases.

## `sources/bpf-next/tools/testing/selftests/kselftest_deps.sh`
- Purpose: dependency checker that scans selftest Makefiles for `LDLIBS` usage, attempts trivial compile links against each referenced library, and reports pass/fail plus suggested target filtering.
- Important symbols: layered scanners `l1_test()`..`l5_test()`, `check_libs()`, `print_results()`, `targets` extraction from top-level `Makefile`.
- Dependencies/config: intended to run from `tools/testing/selftests`, requires a compiler argument, `grep`, `awk`, `sed`, `sort`, and writable temp files.
- Integration role: build-environment audit tool rather than a runtime selftest.
- Risks: Makefile parsing is heuristic and regex-based, so complex variable expansions can be missed or misclassified. It compiles an empty C file with each library independently, which may not capture ordering or multi-lib dependencies.
- Study notes: the five “levels” correspond to increasingly indirect library declaration styles, including `pkg-config` fallbacks and `IOURING_EXTRA_LIBS`.
