## `sources/bpf-next/tools/testing/selftests/filesystems/open_tree_ns/open_tree_ns_test.c`
Purpose: kselftest coverage for `open_tree(OPEN_TREE_NAMESPACE)`, validating namespace creation, `setns()`, mount enumeration, privilege gating, userns behavior, unmount semantics, and unbindable mount handling.

Important symbols/configuration: local fallback `#define OPEN_TREE_NAMESPACE (1 << 1)`; helpers `get_mnt_ns_id*()`, `dump_mounts()`, `log_mount()`; fixtures `open_tree_ns`, `open_tree_ns_caps`, `open_tree_ns_userns`, `open_tree_ns_unbindable`; variants exercise root/subdir/recursive/invalid flag combinations. Uses `listmount()`/`statmount()` to inspect new namespaces and expects `EINVAL` when the kernel lacks support.

Dependencies: `../wrappers.h` for raw mount API syscalls, `../statmount/statmount.h` for `statmount`/`listmount`, `../utils.h` for userns/cap helpers, `kselftest_harness.h` for fixtures/assertions, `linux/nsfs.h` for `NS_GET_MNTNS_ID`.

Integration role: sits at the boundary between new mount API (`open_tree`, `move_mount`-style semantics), namespace introspection UAPI, and privilege model. It also implicitly validates behavior important to container/userns setups.

Risks: tests are environment-sensitive: mount topology, `/tmp`/`/run` availability, root vs unprivileged execution, and kernel feature skew (`ENOSYS`/`EINVAL`) drive many `SKIP`s. `umount_*` cases rely on precise kernel policy differences between userns-created namespace trees and `MS_SLAVE`-prepared trees.

Study notes: the most interesting cases are `requires_cap_sys_admin`, `create_in_userns`, and the paired `umount_fails_einval` / `umount_succeeds`, which encode expected lifecycle restrictions for detached namespace-backed trees. Unbindable coverage also documents recursive copy dropping semantics.

## `sources/bpf-next/tools/testing/selftests/filesystems/overlayfs/Makefile`
Purpose: build rules for overlayfs selftests.

Important symbols/configuration: adds `-Wall`, kernel header includes, links `-lcap`; exports local headers `../wrappers.h` and `log.h`; builds `dev_in_maps` and `set_layers_via_fds`; explicitly links `set_layers_via_fds` with `../utils.c`.

Dependencies: `../../lib.mk` kselftest build framework; `utils.c` only for tests needing namespace/cap/userns helpers.

Integration role: declares the two overlayfs regression tests and their differing helper linkage.

Risks: `-lcap` is mandatory for capability-manipulating tests; missing libcap will break builds. Only one target depends on `utils.c`, so helper availability is not uniform across the directory.

Study notes: useful as the minimal map of which binaries rely on generic filesystem helper code.

## `sources/bpf-next/tools/testing/selftests/filesystems/overlayfs/dev_in_maps.c`
Purpose: verifies that `/proc/self/maps` reports device/inode for an mmap’d overlayfs file consistently with `statx()`.

Important symbols/configuration: `get_file_dev_and_inode()` parses `/proc/self/maps`; `ovl_mount()` constructs tmpfs-backed overlayfs using new mount API syscalls; `test()` creates `test`, mmaps it, compares `stx_dev_major/minor` and `stx_ino` from maps vs `statx`.

Dependencies: `../wrappers.h` syscall wrappers (`fsopen`, `fsconfig`, `fsmount`, `move_mount`, `mount`), `log.h` result helpers, `kselftest.h`.

Integration role: regression coverage for userspace observability of overlay-backed mappings, not overlay data correctness itself.

Risks: assumes `/tmp` is available and can host moved detached mounts; leaks cleanup to a private mount namespace rather than explicit teardown. `/proc/self/maps` parsing is format-sensitive and only matches mapping start address exactly.

Study notes: the comment “overlayfs can't be constructed on top of a detached mount” explains why the tmpfs is first moved onto `/tmp`.

## `sources/bpf-next/tools/testing/selftests/filesystems/overlayfs/log.h`
Purpose: tiny logging/result macro layer used by overlayfs tests.

Important symbols/configuration: `pr_err()` and `pr_fail()` convert messages into kselftest error/fail results and return `-1`; `pr_perror()` appends `%m`.

Dependencies: `ksft_*` logging/result functions from kselftest.

Integration role: standardizes terse error paths in small syscall-heavy tests.

Risks: macros return expressions, so caller control flow depends on understanding that `pr_*` yields `-1`.

Study notes: this file is intentionally minimal; useful when reading tests that return `pr_perror(...)` inline.

## `sources/bpf-next/tools/testing/selftests/filesystems/overlayfs/set_layers_via_fds.c`
Purpose: exhaustive overlayfs configuration tests for setting layers via file descriptors rather than string paths, including many-layer, `O_PATH`, detached-mount, and `override_creds` scenarios.

Important symbols/configuration: fixture manages `/set_layers_via_fds` and `/set_layers_via_fds_tmpfs`; `sys_fsconfig(..., FSCONFIG_SET_FD, ...)` is the core API under test; notable cases are `set_500_layers_via_fds`, `set_override_creds`, `set_override_creds_invalid`, `set_override_creds_nomknod`, and detached-mount layer assembly using `open_tree()` clones.

Dependencies: `kselftest_harness.h`, `../../pidfd/pidfd.h`, `../utils.h`, `../wrappers.h`, `log.h`. Uses userns switching helpers, pidfds, `open_tree`, `move_mount`, `fsopen` APIs.

Integration role: validates modern overlayfs mount API ABI, especially fd-based layer specification and security credential semantics.

Risks: heavy reliance on kernel features and overlayfs option syntax shown in `/proc/self/mountinfo`; tests use hardcoded mountpoints under `/tmp`/`/set_layers_via_fds*`. `set_override_creds_invalid` is subtle: it proves an fs context cannot be modified from the wrong user namespace, using a duplicated predictable fd number across namespaces.

Study notes: key invariant is that plain `"lowerdir"` via `SET_FD` is rejected while repeated `"lowerdir+"`/`"datadir+"` is accepted. Detached-mount tests show overlayfs accepts cloned mount FDs as layers, not just opened directories.

## `sources/bpf-next/tools/testing/selftests/filesystems/statmount/Makefile`
Purpose: build rules for statmount/listmount selftests.

Important symbols/configuration: `-Wall -O2 -g`, kernel/tools include paths, links `-lcap`; builds `statmount_test`, `statmount_test_ns`, `listmount_test`; only `statmount_test_ns` links `../utils.c`.

Dependencies: `../../lib.mk`, `../utils.c`.

Integration role: separates plain syscall ABI tests from namespace-aware tests needing userns helpers.

Risks: same libcap dependency caveat as other filesystem tests.

Study notes: build list maps directly to the three statmount/listmount coverage areas: ordering, base ABI, namespace ABI.

## `sources/bpf-next/tools/testing/selftests/filesystems/statmount/listmount_test.c`
Purpose: simple ordering test for `listmount()`.

Important symbols/configuration: local `LISTMOUNT_REVERSE` fallback, `LISTMNT_BUFFER 10`; `listmount_forward` asserts increasing mount IDs across paginated reads; `listmount_backward` asserts decreasing IDs with reverse flag.

Dependencies: `statmount.h` for syscall wrapper, `kselftest_harness.h`.

Integration role: sanity-checks cursor semantics (`last_mnt_id`) and reverse enumeration flag behavior.

Risks: assumes ID ordering is stable and monotonic according to API contract. It does not verify completeness beyond exhausting the iterator.

Study notes: a minimal test, but it documents the expected iteration protocol for callers.

## `sources/bpf-next/tools/testing/selftests/filesystems/statmount/statmount.h`
Purpose: userspace wrapper/header for `statmount` and `listmount` syscalls plus allocation helpers.

Important symbols/configuration: architecture-specific fallbacks for `__NR_statmount` and `__NR_listmount`; `statmount()` populates `struct mnt_id_req` differently for by-fd and by-id/ns queries; `statmount_alloc*()` auto-grow buffers on `EOVERFLOW`; default starting buffer is `STATMOUNT_BUFSIZE` (`32 KiB`).

Dependencies: kernel UAPI from `<linux/mount.h>`, raw `syscall()` ABI.

Integration role: shared ABI adapter for multiple selftests, especially around mount namespace ID and variable-length string payloads.

Risks: buffer growth is unbounded except by allocation failure; callers must free returned buffers. Assumes kernel `struct mnt_id_req` versioning matches included headers.

Study notes: important file for understanding `STATMOUNT_BY_FD` vs id/ns queries and why many tests use `statmount_alloc()` instead of stack structs.

## `sources/bpf-next/tools/testing/selftests/filesystems/statmount/statmount_test.c`
Purpose: broad statmount/listmount ABI validation in a private chrooted namespace.

Important symbols/configuration: `setup_namespace()` creates `CLONE_NEWNS|CLONE_NEWUSER|CLONE_NEWPID`, remaps ids, bind-mounts a temp root, and `chroot()`s; helpers compare old/new mount IDs via `statx(STATX_MNT_ID[_UNIQUE])`; test set covers zero-mask, `STATMOUNT_MNT_BASIC`, `STATMOUNT_SB_BASIC`, string fields, mount options parsing, mount tree enumeration, and by-fd behavior on mounted and unmounted mounts.

Dependencies: `statmount.h`, `kselftest.h`, `statx`, `statfs`, `/proc/self/mountinfo`.

Integration role: the main ABI conformance test for statmount string layout, flags, mount ID relationships, and fd-based lookup semantics.

Risks: mountinfo parsing is brittle but deliberate; one bug stands out: `for (s = known_fs; s != NULL; s++)` should conceptually test `*s`, so the unknown-fs fallback is not very trustworthy. Cleanup depends on `atexit(cleanup_namespace)` after chroot manipulations.

Study notes: the string-boundary tests are especially valuable because they exercise exact-size vs short-buffer `EOVERFLOW` semantics. By-fd tests also show `STATMOUNT_MNT_POINT` may be absent when the path is unreachable from current root.

## `sources/bpf-next/tools/testing/selftests/filesystems/statmount/statmount_test_ns.c`
Purpose: validates `STATMOUNT_MNT_NS_ID` and cross-namespace `listmount()`/`statmount()` use.

Important symbols/configuration: explicit result codes `NSID_PASS/FAIL/SKIP/ERROR`; `get_mnt_ns_id()` reads `NS_GET_MNTNS_ID`; `_test_statmount_mnt_ns_id*()` validate namespace ID reporting by mount ID and by mount fd, including disappearance after unmount; `validate_external_listmount()` inspects a child’s mount namespace from the parent using `mnt_ns_id`.

Dependencies: `statmount.h`, `../utils.h`, `linux/nsfs.h`, `kselftest.h`.

Integration role: proves the namespace-aware parts of the ABI work both internally and for external observers given a namespace ID.

Risks: includes a `sleep(60)` on failure to open an ns path, which is unusual and can stall the suite. Parent/child pipe coordination is simple but sensitive to unexpected exits.

Study notes: the key behavior is that `statmount(..., STATMOUNT_BY_FD)` stops reporting `STATMOUNT_MNT_NS_ID` once the referenced mount is detached/unmounted.

## `sources/bpf-next/tools/testing/selftests/filesystems/utils.c`
Purpose: shared filesystem selftest support for user namespace creation, uid/gid mapping, capability dropping, process synchronization, and mount-id lookup.

Important symbols/configuration: internal linked-list model for id mappings; `do_clone()` uses an 8 MiB stack; `get_userns_fd*()` synthesizes user namespaces and returns namespace fds; `switch_ids()`, `setup_userns()`, `enter_userns()`, `caps_down()`, `cap_down()`, `wait_for_pid()`, `get_unique_mnt_id()` are the exported workhorses.

Dependencies: libcap, raw namespace syscalls, `/proc/<pid>/{uid,gid}_map`, `/proc/<pid>/setgroups`, `statx`, `wrappers.h`, `kselftest.h`.

Integration role: central helper layer for filesystem tests that need realistic namespace/capability setup without duplicating low-level procfs mapping logic.

Risks: some return conventions are inconsistent (`bool`-typed helpers returning negative errno via `syserror`); `create_userns_hierarchy()` uses `CLONE_FILES|CLONE_VM`, which makes fd/memory interactions subtle. Several helpers assume procfs mapping writes are permitted in the runtime environment.

Study notes: `setup_userns()` creates both mount and user namespaces and privatizes `/`; `enter_userns()` only creates a user namespace. That difference matters in tests relying on mount isolation.

## `sources/bpf-next/tools/testing/selftests/filesystems/utils.h`
Purpose: public declarations and a small inline `switch_userns()` helper for `utils.c`.

Important symbols/configuration: exports namespace FD creation, cap manipulation, ID switching, namespace setup, pid waiting, file writing, and mount ID lookup. `switch_userns()` composes `setns(CLONE_NEWUSER)`, `switch_ids()`, and optional `caps_down()`.

Dependencies: libcap types, namespace syscalls, `utils.c`.

Integration role: shared contract for filesystem selftests.

Risks: `switch_userns()` only enters a user namespace, not a mount namespace, and callers must understand that distinction.

Study notes: this header is the quickest summary of the helper API surface used across overlayfs/statmount/open_tree tests.

## `sources/bpf-next/tools/testing/selftests/filesystems/wrappers.h`
Purpose: raw syscall wrappers and compatibility constants for new mount API and mount-related statx extensions.

Important symbols/configuration: wrappers for `fsopen`, `fsconfig`, `fsmount`, `mount`, `move_mount`, `open_tree`; arch-specific fallback syscall numbers for `move_mount` and `open_tree`; fallbacks for `STATX_MNT_ID_UNIQUE`, `MOVE_MOUNT_*`, `OPEN_TREE_*`, `AT_RECURSIVE`.

Dependencies: kernel UAPI headers and `syscall()`.

Integration role: lets selftests target newer kernel features even with older libc/kernel-header combinations.

Risks: correctness depends on syscall number tables matching the running architecture. It does not wrap every new mount syscall, only the subset used here.

Study notes: many filesystem tests depend on this header more than on libc mount helpers.

## `sources/bpf-next/tools/testing/selftests/filesystems/xattr/Makefile`
Purpose: build rules for socket/xattr filesystem selftests.

Important symbols/configuration: builds `xattr_socket_test`, `xattr_sockfs_test`, `xattr_socket_types_test`; only kernel header include path is added.

Dependencies: `../../lib.mk`.

Integration role: groups three complementary xattr-on-socket test binaries.

Risks: no extra libraries; runtime feature support is the main variable, not build complexity.

Study notes: mapping is straightforward: path-based Unix sockets, generic sockfs sockets, and cross-socket-family coverage.

## `sources/bpf-next/tools/testing/selftests/filesystems/xattr/xattr_socket_test.c`
Purpose: validates xattr operations on path-bound Unix domain sockets whose inode lives on the backing filesystem.

Important symbols/configuration: variants across `SOCK_STREAM`, `SOCK_DGRAM`, `SOCK_SEQPACKET`; tests cover set/get/list/remove, persistence after socket close, update semantics, `XATTR_CREATE`/`XATTR_REPLACE`, multiple attrs, empty values, size queries, buffer-too-small, large values, `l*xattr`, and limited `trusted.*` coverage with capability-sensitive skip logic.

Dependencies: filesystem xattr syscalls, `kselftest_harness.h`.

Integration role: confirms that bound AF_UNIX socket inodes behave like ordinary filesystem inodes for xattr purposes.

Risks: assumes `/tmp` backing fs supports `user.*` xattrs; trusted namespace behavior depends on capabilities and filesystem policy. `strncpy` into `sun_path` is safe here but still a fixed-size path contract.

Study notes: the trusted tests intentionally accept either `ENODATA` or `EPERM` for unprivileged reads, reflecting differing kernel/filesystem policy points.

## `sources/bpf-next/tools/testing/selftests/filesystems/xattr/xattr_socket_types_test.c`
Purpose: checks fd-based xattrs on sockets from multiple families and on abstract AF_UNIX sockets.

Important symbols/configuration: variants for `AF_INET`, `AF_INET6`, `AF_NETLINK`, `AF_PACKET`; `set_get_list_remove` uses `fsetxattr`/`fgetxattr`/`flistxattr`/`fremovexattr`; separate fixture binds an abstract namespace AF_UNIX socket and verifies fd-based xattr access.

Dependencies: socket APIs, xattr syscalls, `linux/netlink.h`, `kselftest_harness.h`.

Integration role: demonstrates that sockfs-backed socket inodes, regardless of address family, expose xattrs through fd APIs.

Risks: some socket families may require capabilities or be unsupported, so setup skips on `EAFNOSUPPORT`/`EPERM`/`EACCES`. Abstract socket coverage is AF_UNIX-specific and fd-only.

Study notes: useful contrast with `xattr_socket_test.c`: path-based vs pure sockfs inodes.

## `sources/bpf-next/tools/testing/selftests/filesystems/xattr/xattr_sockfs_test.c`
Purpose: thorough xattr behavior and limit enforcement tests for sockfs socket inodes.

Important symbols/configuration: tests `user.*` set/get/list/remove/update semantics, `system.sockprotoname` visibility in lists, per-inode count limit `SIMPLE_XATTR_MAX_NR = 128`, total size limit `SIMPLE_XATTR_MAX_SIZE = 128 KiB`, and independence across two sockets.

Dependencies: xattr fd APIs, `kselftest_harness.h`.

Integration role: encodes expected sockfs xattr policy, including explicit resource limits and reserved system xattr presence.

Risks: hardcodes current kernel limits from `include/linux/xattr.h`; if kernel limits change, tests will need updates. `XATTR_SIZE_MAX` fallback may differ from system headers on unusual environments.

Study notes: the limit tests are the most ABI-relevant part; they assert ENOSPC behavior for both count and aggregate-size exhaustion.

## `sources/bpf-next/tools/testing/selftests/firmware/Makefile`
Purpose: build/install rules for firmware-loading selftests.

Important symbols/configuration: `TEST_PROGS := fw_run_tests.sh`; helper scripts as `TEST_FILES`; C helper binary `fw_namespace` as `TEST_GEN_FILES`.

Dependencies: `../lib.mk`.

Integration role: combines shell-driven test orchestration with one compiled namespace helper.

Risks: shell scripts assume a specific kernel test module/sysfs environment more than build complexity.

Study notes: only `fw_namespace` is compiled; everything else is harness shell.

## `sources/bpf-next/tools/testing/selftests/firmware/fw_fallback.sh`
Purpose: tests firmware sysfs fallback loading and cancellation paths, including custom fallback triggers.

Important symbols/configuration: requires `TEST_REQS_FW_SYSFS_FALLBACK="yes"` and no custom path override; helpers `load_fw`, `load_fw_cancel`, `load_fw_custom*`, `load_fw_fallback_with_child`; `run_sysfs_main_tests()` covers timeout, wrong-content load, correct load, cancellation, and `SIGCHLD` interruption tolerance; `run_sysfs_custom_load_tests()` covers custom fallback path.

Dependencies: `fw_lib.sh`, sysfs nodes under `$DIR`, `/sys/class/firmware/timeout`.

Integration role: validates the userspace-helper fallback ABI and test_firmware module control files.

Risks: highly environment-dependent; distributions with udev rules that auto-cancel fallback requests are explicitly called out as incompatible unless adjusted. Busy-wait loops poll for `loading` files with coarse timeouts.

Study notes: the script distinguishes kernel standard fallback (`trigger_request`) from custom fallback (`trigger_custom_fallback`) and treats missing custom trigger as skip.

## `sources/bpf-next/tools/testing/selftests/firmware/fw_filesystem.sh`
Purpose: validates firmware loading from filesystem paths, async/platform triggers, batched request interfaces, partial loads, and compressed firmware variants.

Important symbols/configuration: requires custom firmware path override; manipulates sysfs config files like `config_name`, `config_into_buf`, `config_partial`, `config_buf_size`, `trigger_batched_requests*`, `release_all_firmware`; `do_tests()` repeats request patterns across normal/missing/compressed scenarios; supports both XZ and ZSTD if configured and binaries are available.

Dependencies: `fw_lib.sh`, `xz`, `zstd` optionally, test_firmware sysfs driver interface.

Integration role: broadest firmware selftest script, covering normal request paths and batch APIs exposed by the kernel test driver.

Risks: large script with many sysfs side effects; assumes exact semantics of driver-specific configuration files. Uses shell string slicing for partial comparisons, so content is treated as text-like data.

Study notes: “nofile” tests are about avoiding hangs and wrong success, not just error codes. Compression helpers model both plain+compressed and compressed-only lookup precedence.

## `sources/bpf-next/tools/testing/selftests/firmware/fw_lib.sh`
Purpose: shared shell helper library for firmware selftests.

Important symbols/configuration: establishes `$DIR=/sys/devices/virtual/misc/test_firmware`; discovers kernel config/support bits via `/proc/config.gz` or heuristics; sets and restores firmware path/timeout/sysfs-fallback sysctls; creates temporary firmware payloads and random files; central cleanup via `test_finish()`.

Dependencies: root privileges, `modprobe`, optional `configs` module, optional `xz`/`zstd`, sysfs knobs under firmware class.

Integration role: common environment/bootstrap layer for all firmware scripts.

Risks: global state mutation is extensive: module autoloading, `/sys/module/firmware_class/parameters/path`, `/proc/sys/kernel/firmware_config/*`, timeout tuning. Scripts rely on `trap` cleanup to restore state.

Study notes: if `/proc/config.gz` is unavailable, feature detection falls back to heuristics, reducing certainty for some skip decisions.

## `sources/bpf-next/tools/testing/selftests/firmware/fw_namespace.c`
Purpose: compiled test for the invariant that firmware loading resolves from PID 1’s mount namespace rather than the requester’s private mount namespace.

Important symbols/configuration: `setup_fw()` writes a test payload into `/lib/firmware`; `test_fw_in_ns()` forks, lets the child `unshare(CLONE_NEWNS)`, selectively hides/unhides `/lib/firmware`, then triggers a firmware request via a supplied sysfs path. Main runs positive and negative cases.

Dependencies: mount namespace APIs, writable `/lib/firmware`, test_firmware trigger sysfs path supplied by caller.

Integration role: provides namespace behavior coverage that is awkward to express in shell alone.

Risks: assumes it can mount tmpfs on `/lib/firmware` and that parent namespace approximates PID 1’s filesystem view closely enough for the test. Cleanup is manual and failure paths call `die()`.

Study notes: the negative case blocks firmware only in the parent namespace and unblocks it in the child, expecting the request still to fail because kernel lookup is anchored to PID 1’s namespace.

## `sources/bpf-next/tools/testing/selftests/firmware/fw_run_tests.sh`
Purpose: top-level firmware test orchestrator across emulated kernel configuration modes.

Important symbols/configuration: runs `fw_namespace` first, then calls `fw_filesystem.sh`, `fw_fallback.sh`, and `fw_upload.sh` under combinations of `force_sysfs_fallback` / `ignore_sysfs_fallback` to emulate rare/distro/android firmware-loader configs.

Dependencies: `fw_lib.sh` for module/setup/sysctl helpers, the three scripts, and `fw_namespace`.

Integration role: aggregates the whole firmware selftest suite into one entry point.

Risks: depends on writable kernel fallback control knobs; otherwise it falls back to “current config only” mode. Side effects stack across script invocations.

Study notes: the config labels are documentation in themselves for expected firmware-loader deployment profiles.

## `sources/bpf-next/tools/testing/selftests/firmware/fw_upload.sh`
Purpose: validates firmware upload ABI exposed by the test_firmware driver, including registration, data transfer, cancellation, injected device errors, oversize handling, and multi-device independence.

Important symbols/configuration: `progress_states`, `errors`, `error_abort`; helper flow is `upload_register` -> `loading/data` writes -> `status/error` polling -> `upload_read` verification -> `upload_unregister`; `random_firmware()` generates payloads from `/dev/urandom`.

Dependencies: `fw_lib.sh`, sysfs upload nodes, `dd`, `cmp`.

Integration role: tests the less common “device uploads firmware supplied by userspace” path, not request_firmware consumption.

Risks: timing/polling loops are tight but finite; driver-specific status strings are hardcoded. Temporary random payloads are stored in `/tmp`.

Study notes: error injection is encoded as textual control records written into the device’s `data` file, making the test interface itself part of the ABI under test.

## `sources/bpf-next/tools/testing/selftests/fpu/Makefile`
Purpose: build/install rules for FPU selftests.

Important symbols/configuration: links math library `-lm`; builds `test_fpu`; installs `run_test_fpu.sh`.

Dependencies: `../lib.mk`.

Integration role: pairs a simple userspace test binary with a root-only module-loading runner.

Risks: runtime requires the `test_fpu` kernel module and debugfs exposure.

Study notes: build side is minimal; almost all complexity is runtime setup.

## `sources/bpf-next/tools/testing/selftests/fpu/run_test_fpu.sh`
Purpose: root-only runner that loads the `test_fpu` kernel module, mounts debugfs if needed, and stresses `test_fpu` across CPUs.

Important symbols/configuration: checks `modprobe`/`modinfo`, derives `NR_CPUS`, runs `./test_fpu` 1000 times per CPU in background loops, then unloads the module.

Dependencies: root, `test_fpu` module, debugfs, `test_fpu` binary.

Integration role: stress harness around the single binary test.

Risks: spawns a large number of concurrent background processes and does not `wait` before `rmmod test_fpu`; that makes teardown timing fragile and could race with running tests.

Study notes: this is more of a stress driver than a TAP/kselftest-style result aggregator.

## `sources/bpf-next/tools/testing/selftests/fpu/test_fpu.c`
Purpose: validates that kernel FPU use via the `test_fpu` helper does not corrupt userspace rounding mode or exception-mask state.

Important symbols/configuration: reads `/sys/kernel/debug/selftest_helpers/test_fpu` under default rounding, `FE_DOWNWARD`, and with all exceptions unmasked via `feenableexcept(FE_ALL_EXCEPT)`; checks `fegetround()` and `fegetexcept()` remain unchanged.

Dependencies: debugfs helper file from kernel module, libc fenv APIs.

Integration role: user-mode probe for kernel/user FPU context separation.

Risks: comments note that exception-mask tests can crash a misbehaving kernel. Output format is ad hoc (`[OK]`, `[FAIL]`, `[SKIP]`) rather than kselftest harness macros.

Study notes: the file is small but encodes a meaningful ABI expectation: kernel FP operations must preserve user FPU control state across syscalls.

## `sources/bpf-next/tools/testing/selftests/ftrace/Makefile`
Purpose: build/install rules for ftrace selftests.

Important symbols/configuration: declares extended script `ftracetest`, ktap variant, support files `test.d` and `settings`, generated helper `poll`, and cleans `$(OUTPUT)/logs/*`.

Dependencies: `../lib.mk`.

Integration role: this snippet only shows inclusion of `poll` as a compiled utility used by broader ftrace scripts.

Risks: not enough visible context to assess full suite behavior.

Study notes: `all:` is empty because the real work is delegated to `lib.mk` and scripts.

## `sources/bpf-next/tools/testing/selftests/ftrace/poll.c`
Purpose: tiny utility to poll a file for `POLLIN` or `POLLPRI`, optionally with timeout, and return status for scripts.

Important symbols/configuration: options `-I`, `-P`, `-t timeout`; for `POLLIN`, performs a draining read loop first to clear pending data; returns `1` on timeout, `0` on event, `-1` on usage/open/poll failure.

Dependencies: standard `poll(2)`, file I/O.

Integration role: script-friendly helper for ftrace trigger files or tracefs/debugfs interfaces that expose readiness via poll.

Risks: returns `-1` from `main`, which becomes shell exit status `255`; scripts must treat nonzero generically. Reset-by-read only applies to `POLLIN`, not `POLLPRI`.

Study notes: the read-drain step is the main behavior to notice when interpreting polling results in tests.

## `sources/bpf-next/tools/testing/selftests/futex/Makefile`
Purpose: top-level futex selftest build/install/clean orchestration.

Important symbols/configuration: delegates to `functional` subdir, copies `run.sh` into per-output build dir, and overrides install/clean rules to recurse into subdirectories.

Dependencies: `../lib.mk`, `rsync`.

Integration role: packaging layer over the functional futex suite.

Risks: assumes `rsync` is available during builds/installs. No direct test binaries are declared here.

Study notes: good map of the suite structure: the visible subset only includes `functional`.

## `sources/bpf-next/tools/testing/selftests/futex/functional/Makefile`
Purpose: build rules for functional futex tests.

Important symbols/configuration: checks `libnuma >= 2.0.18`; sets large-feature CFLAGS (`-pthread`, 64-bit file/time ABI macros); links `-lpthread -lrt` and optionally `-lnuma`; enumerates all generated binaries and `run.sh`.

Dependencies: futex headers under `../include`, kselftest `lib.mk`, optional libnuma.

Integration role: central manifest of futex functional coverage.

Risks: NUMA-specific tests compile conditionally based on pkg-config, so coverage varies by build host.

Study notes: `-D_TIME_BITS=64` matters because futex time ABI selection in headers depends on it.

## `sources/bpf-next/tools/testing/selftests/futex/functional/futex_numa.c`
Purpose: ad hoc NUMA-aware futex2 lock/contention exerciser.

Important symbols/configuration: `struct futex_numa_32` packs lock word and node into one `u64`; `futex_numa_32_lock()` uses 64-bit CAS to update both consistently and waits via `futex2_wait`; `-N` enables `FUTEX2_NUMA`; threads verify shared counters remain consistent while optionally printing node changes.

Dependencies: `futextest.h`, `futex2test.h`, pthreads, futex2 syscalls.

Integration role: more of a stress/demo program than a strict assertion-heavy kselftest harness test.

Risks: almost no pass/fail reporting besides assertions and process exit; output is observational. Global state and lack of cleanup are acceptable for a short-lived stress tool but weak for deterministic CI.

Study notes: the lock design is useful for studying how node metadata can be carried inside the futex word pair.

## `sources/bpf-next/tools/testing/selftests/futex/functional/futex_numa_mpol.c`
Purpose: harnessed tests for futex2 NUMA and MPOL-related behavior, including alignment and memory-boundary faults.

Important symbols/configuration: spawns `MAX_THREADS` waiters on a `struct futex32_numa`; `__test_futex()` repeatedly calls `futex2_wake`; tests cover regular operation, misalignment (`EINVAL`), inaccessible memory (`EFAULT`), RO/no-access mappings, and optional mempolicy/home-node checks with `FUTEX2_MPOL`.

Dependencies: futex2 headers, kselftest harness, optional libnuma and `mbind`/`numa_set_mempolicy_home_node`.

Integration role: ABI-focused NUMA validation for futex2 wake semantics and argument checking.

Risks: MPOL section is marked “Does not work as expected” and is best treated as provisional coverage. Pointer arithmetic on `void *` for `mprotect` ranges assumes GNU C extensions.

Study notes: unlike `futex_numa.c`, this file is structured as a real kselftest with explicit negative tests.

## `sources/bpf-next/tools/testing/selftests/futex/functional/futex_priv_hash.c`
Purpose: tests `prctl(PR_FUTEX_HASH, ...)` for per-process private futex hash sizing, auto-init, auto-growth, manual override, and fallback to global hash.

Important symbols/configuration: local fallback defines for `PR_FUTEX_HASH_*`; helper setters/getters; thread swarm with PI mutex contention to provoke futex usage; `futex_dummy_op()` forces delayed auto-resize progress by creating timed futex contention.

Dependencies: `prctl`, pthreads, kselftest harness.

Integration role: covers a newer process-level futex tuning ABI.

Risks: auto-resize timing is heuristic and retried up to 20 times; behavior depends on CPU count (>16 needed for auto-growth check). Global hash switch is irreversible in the process, so test order matters.

Study notes: the file documents important semantics: bucket hash is lazily initialized on first thread/futex use, manual setting disables future auto-resize, and setting slots to `0` requests shared/global hash permanently.

## `sources/bpf-next/tools/testing/selftests/futex/functional/futex_requeue.c`
Purpose: basic futex requeue behavior tests without PI.

Important symbols/configuration: global `f1`; `waiterfn()` waits with timeout; `requeue_single` requeues one waiter then wakes on `f2`; `requeue_multiple` creates 10 waiters, wakes 3 during requeue, then wakes the remaining 7 from `f2`.

Dependencies: `futextest.h`, pthreads, kselftest harness.

Integration role: simple correctness coverage for `FUTEX_CMP_REQUEUE` and subsequent wake counts.

Risks: threads are not joined, so tests assume wakeup/exit is sufficient before process teardown. Sleep-based synchronization (`usleep(WAKE_WAIT_US)`) is coarse.

Study notes: small but good reference for expected `futex_cmp_requeue` return values.

## `sources/bpf-next/tools/testing/selftests/futex/functional/futex_requeue_pi.c`
Purpose: extensive parameterized test for PI-aware futex requeue with signal/broadcast/owner/lock/timeout combinations.

Important symbols/configuration: fixture variants generated by `FIXTURE_VARIANT_ADD_TIMEOUT`; waiter threads call `futex_wait_requeue_pi`, wakers use either repeated `futex_cmp_requeue_pi` broadcast or signal-style loops, optional third-party owner holds the PI futex, and optional lock/unlock around requeue emulates condition-variable usage.

Dependencies: `atomic.h`, `futextest.h`, pthread RT scheduling attributes, kselftest harness.

Integration role: principal behavioral coverage for complex `FUTEX_WAIT_REQUEUE_PI` / `FUTEX_CMP_REQUEUE_PI` interactions.

Risks: depends on real-time scheduling requests succeeding; timing and repeated loops (`MAX_WAKE_ITERS`) can be sensitive to scheduler behavior. Fail path reporting is somewhat fragmented because worker threads may call `ksft_exit_fail_msg()` directly.

Study notes: this file models PI condition-variable semantics rather than just raw syscall success.

## `sources/bpf-next/tools/testing/selftests/futex/functional/futex_requeue_pi_mismatched_ops.c`
Purpose: ensures the kernel rejects `FUTEX_CMP_REQUEUE_PI` when the waiter slept with plain `FUTEX_WAIT`.

Important symbols/configuration: child blocks on `f1` via `futex_wait`; parent attempts `futex_cmp_requeue_pi` and expects `EINVAL`; if so, it cleans up with `futex_wake`.

Dependencies: `futextest.h`, pthreads, kselftest harness.

Integration role: negative test for waiter/requeue op mismatch detection.

Risks: uses `sleep(1)` to let child enter kernel wait; success/fail messaging has a typo at the end, where the else branch prints “passed” even on failure condition.

Study notes: the core ABI assertion is sound even if the final reporting string is sloppy.

## `sources/bpf-next/tools/testing/selftests/futex/functional/futex_requeue_pi_signal_restart.c`
Purpose: tests signal handling around `futex_wait_requeue_pi`: restart before requeue, `EWOULDBLOCK` after requeue.

Important symbols/configuration: `SIGUSR1` handler logs whether signal came before/after requeue; waiter blocks in `futex_wait_requeue_pi`; main repeatedly signals before successful requeue, then signals after requeue and joins waiter before unlocking PI futex.

Dependencies: `atomic.h`, `futextest.h`, pthread RT scheduling setup, kselftest harness.

Integration role: targets a subtle restart-vs-return semantic corner case in PI requeue.

Risks: timing is intentionally racy and retried until a successful requeue occurs. This is a logic-heavy test with modest direct pass reporting.

Study notes: valuable if studying how the kernel transitions waiters from non-PI to PI state under signal delivery.

## `sources/bpf-next/tools/testing/selftests/futex/functional/futex_wait.c`
Purpose: basic wait/wake coverage for private futexes, shared anonymous memory, and shared file-backed mappings.

Important symbols/configuration: global `futex` pointer and `waiterfn`; tests use `FUTEX_PRIVATE_FLAG`, System V shared memory, and `mmap(MAP_SHARED)` on a file.

Dependencies: `futextest.h`, pthreads, shm APIs, kselftest harness.

Integration role: baseline coverage for addressing-mode differences in classic futex usage.

Risks: waiters are not joined. File-backed test uses a fixed filename `futex_shm_file` in CWD and removes it afterward.

Study notes: useful primer for how the suite distinguishes private vs shared futex domains.

## `sources/bpf-next/tools/testing/selftests/futex/functional/futex_wait_private_mapped_file.c`
Purpose: regression test for futex behavior on private file mappings that can transition from file-backed to anon semantics after write.

Important symbols/configuration: global `val = 1`; waiter expects `futex_wait(&val, 1, ...)` to wake after main sets `val = 2` and does `futex_wake`; 5-second timeout guards against hangs.

Dependencies: `futextest.h`, pthreads, kselftest harness.

Integration role: historical edge-case coverage for futex keying on COW/private file mappings.

Risks: despite the description, the visible code does not actually create or map a file; it tests a global variable. That suggests either a simplification/regression in the test or a mismatch between comment/history and current implementation.

Study notes: the comment is more informative than the present code; worth checking against upstream history if studying this case further.

## `sources/bpf-next/tools/testing/selftests/futex/functional/futex_wait_timeout.c`
Purpose: timeout semantics coverage for classic futex wait, wait bitset, requeue PI, lock PI, and futex2 `waitv`.

Important symbols/configuration: `timeout_ns` default 100 µs; `futex_get_abs_timeout()` builds absolute times; `get_pi_lock()` holds a PI lock forever to force timeout; `test_timeout()` normalizes expected error checking.

Dependencies: `futextest.h`, `futex2test.h`, pthreads, kselftest harness.

Integration role: validates per-op clock and timeout ABI behavior, including the special realtime-only interpretation of `FUTEX_LOCK_PI`.

Risks: tests rely on very small timeouts, so noisy environments may be marginal. The `lock_pi` invalid-flag case expects `ENOSYS`, reflecting kernel ABI quirks rather than intuitive `EINVAL`.

Study notes: the comments around `FUTEX_LOCK_PI` realtime semantics are particularly useful.

## `sources/bpf-next/tools/testing/selftests/futex/functional/futex_wait_uninitialized_heap.c`
Purpose: verifies that a zero-filled anonymous page does not spuriously block `FUTEX_WAIT` when the expected value is nonzero.

Important symbols/configuration: maps one anonymous page, starts a waiter expecting value `1`, and after 5 seconds asserts the child did not remain blocked and only saw `EWOULDBLOCK`.

Dependencies: `futextest.h`, pthreads, kselftest harness.

Integration role: zero-page/uninitialized-heap edge-case regression test.

Risks: sleep-based detection is slow and there is no thread join or unmap cleanup.

Study notes: the expected behavior comes from anonymous mappings being zero-initialized, making the expected value mismatch immediate.

## `sources/bpf-next/tools/testing/selftests/futex/functional/futex_wait_wouldblock.c`
Purpose: negative tests for `EWOULDBLOCK` on classic `futex_wait` and futex2 `futex_waitv` when expected value does not match.

Important symbols/configuration: short timeout, `f1+1` mismatch, absolute monotonic timeout for `waitv`.

Dependencies: `futextest.h`, `futex2test.h`, kselftest harness.

Integration role: simplest ABI guard for mismatch-fast-fail behavior.

Risks: very small timeout is irrelevant here because mismatch should short-circuit immediately.

Study notes: good small entry point for understanding wait precondition semantics.

## `sources/bpf-next/tools/testing/selftests/futex/functional/futex_waitv.c`
Purpose: tests futex2 `waitv` across private/shared waits and several invalid-input cases.

Important symbols/configuration: `NR_FUTEXES 30`; waiter expects wake index `NR_FUTEXES - 1`; shared case uses SysV SHM per waiter; negative tests try missing `FUTEX_32`, unaligned/NULL addresses, and invalid clockid.

Dependencies: `futextest.h`, `futex2test.h`, pthreads, shm APIs, kselftest harness.

Integration role: main multi-wait futex2 syscall coverage.

Risks: several negative tests appear to have inverted result logic: they treat `res == EINVAL` as failure rather than checking `res < 0 && errno == EINVAL`. That weakens trust in those specific assertions.

Study notes: the success-path tests are clearer than the invalid-input tests.

## `sources/bpf-next/tools/testing/selftests/futex/functional/robust_list.c`
Purpose: tests robust futex list syscalls and kernel exit-time cleanup semantics, including `list_op_pending`, multi-element lists, and malformed circular lists.

Important symbols/configuration: wrappers for `set_robust_list`/`get_robust_list`; `struct lock_struct` embeds futex word plus robust-list node; `mutex_lock()` is a minimal robust-lock implementation; clone-based child helpers simulate dying while holding locks; tests cover self/child list retrieval and waking waiters with `FUTEX_OWNER_DIED`.

Dependencies: `futextest.h`, kselftest harness, clone/mmap barriers, robust futex UAPI.

Integration role: rare but important ABI coverage for userspace-managed robust mutex metadata.

Risks: custom mutex implementation is intentionally incomplete and only suitable for test scenarios. Some waits use `wait()` instead of `waitpid()` and can be sensitive if additional children exist.

Study notes: this is one of the richer educational files in the subset because it shows how robust lists are meant to be wired up in userspace.

## `sources/bpf-next/tools/testing/selftests/futex/functional/run.sh`
Purpose: serial shell runner for the functional futex binaries.

Important symbols/configuration: invokes each compiled test in order, with blank lines between groups.

Dependencies: the compiled binaries in the same directory.

Integration role: convenience wrapper used by higher-level `futex/run.sh`.

Risks: omits some generated binaries from the Makefile (`futex_numa`, `robust_list` are not run here in the visible script), so build coverage and run coverage differ.

Study notes: useful for spotting which tests are considered part of the default functional run.

## `sources/bpf-next/tools/testing/selftests/futex/include/atomic.h`
Purpose: simple GCC builtin wrappers for integer atomics used by older futex tests.

Important symbols/configuration: `atomic_t`, `ATOMIC_INITIALIZER`, `atomic_cmpxchg`, `atomic_inc`, `atomic_dec`, `atomic_set`.

Dependencies: GCC sync builtins.

Integration role: compatibility shim for legacy-style futex tests that predate C11 atomics.

Risks: only supports `int`-sized atomics and uses older `__sync_*` builtins.

Study notes: tiny but central to waiter/waker counters in PI tests.

## `sources/bpf-next/tools/testing/selftests/futex/include/futex2test.h`
Purpose: futex2 syscall numbers, struct fallback, flags, and helper wrappers.

Important symbols/configuration: fallback `__NR_futex_waitv`, `__NR_futex_wake`, `__NR_futex_wait`; defines `struct futex_waitv` if absent; provides `futex_waitv()`, `futex2_wait()`, `futex2_wake()` wrappers; defines `struct futex32_numa`.

Dependencies: `linux/time_types.h`, `stdint.h`, `syscall()`, classic futex flags from included headers.

Integration role: adapter layer for newer futex2 tests independent of libc support.

Risks: `futex_waitv()` dereferences `timo` unconditionally when building `__kernel_timespec`, so callers must pass non-NULL in this visible implementation.

Study notes: pairs with `futextest.h`; classic and futex2 helpers coexist in the suite.

## `sources/bpf-next/tools/testing/selftests/futex/include/futextest.h`
Purpose: classic futex syscall wrapper library for tests, including fallback op definitions and time64 compatibility logic.

Important symbols/configuration: `futex_t`, `FUTEX_INITIALIZER`; fallback op codes for `WAIT_BITSET`, `WAIT_REQUEUE_PI`, `CMP_REQUEUE_PI`; `SYS_futex` remapping to `SYS_futex_time64` on 32-bit time64 setups; macro `futex(...)` and inline wrappers for wait/wake/bitset/PI/requeue ops and simple atomic helpers.

Dependencies: `linux/futex.h`, raw `syscall()`, libc syscall numbers.

Integration role: foundational user ABI layer for nearly all classic futex tests in the subset.

Risks: macro-based core wrapper relies on overloaded argument meanings; callers must understand each op’s timeout/val semantics. Time64 compatibility is subtle but necessary.

Study notes: if reading any futex test, this header explains almost all syscall invocation patterns.

## `sources/bpf-next/tools/testing/selftests/futex/run.sh`
Purpose: top-level futex test runner that enables optional color and delegates to `functional/run.sh`.

Important symbols/configuration: probes `tput` color support, exports `USE_COLOR`, then runs `(cd functional; ./run.sh)`.

Dependencies: shell, `tput`, functional subdir runner.

Integration role: umbrella entry point for the visible futex subset.

Risks: no aggregation beyond what subtests print; future subdirs would need manual addition unless hidden elsewhere.

Study notes: intentionally thin wrapper.

## `sources/bpf-next/tools/testing/selftests/gen_kselftest_tar.sh`
Purpose: generates an installable kselftest tarball in several compression formats.

Important symbols/configuration: accepts `tar`, `targz`, `tarbz2`, `tarxz`; runs `./kselftest_install.sh` into a staging dir `kselftest_install/kselftest`, then tars it and removes staging.

Dependencies: `kselftest_install.sh`, `tar`, shell.

Integration role: packaging utility for distributing built selftests outside the source tree.

Risks: uses backticks and unquoted variables in places; assumes current directory contains the install script and writable output location.

Study notes: “Consider using `make gen_tar` instead” indicates this script is legacy convenience, not necessarily the preferred interface.

## `sources/bpf-next/tools/testing/selftests/gpio/Makefile`
Purpose: build/install rules for GPIO selftests.

Important symbols/configuration: shell test scripts in `TEST_PROGS`, one support script in `TEST_FILES`, compiled helpers in `TEST_GEN_PROGS_EXTENDED`, standard `-O2 -g -Wall $(KHDR_INCLUDES)`.

Dependencies: `../lib.mk`.

Integration role: only exposes the manifest of GPIO selftests in this subset; source for the binaries/scripts is not included here.

Risks: none visible beyond standard kselftest build dependencies.

Study notes: in this work item it functions mainly as an inventory file, not behavior-bearing code.
