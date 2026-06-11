## `sources/bpf-next/tools/testing/selftests/gpio/gpio-aggregator.sh`
- Purpose: end-to-end kselftest for `gpio-aggregator`, covering configfs/sysfs creation paths, reconfiguration rules, deferred probe behavior, module unload semantics, forwarding correctness, and a stress race around `new_device`/`delete_device` plus module reloads.
- Important symbols/config: `CONFIGFS_SIM_DIR`, `CONFIGFS_AGG_DIR`, `SYSFS_AGG_DIR`, helper families `sim_*` and `agg_*`, and external helpers `gpio-chip-info`, `gpio-line-name`, `gpio-mockup-cdev`. It bootstraps two `gpio-sim` chips with two 16-line banks each and validates both configfs state and live character-device-visible state.
- Integration/risk/study: tightly coupled to kernel configfs/sysfs layout and module behavior; many assertions intentionally verify that live/offline/deferred states differ. Shell risks are timing sensitivity (`sleep 0.1`, `sleep 1`), unquoted globs/vars in some places, and dependence on exact sysfs topology under `/sys/devices/platform/$DEV_NAME`.

## `sources/bpf-next/tools/testing/selftests/gpio/gpio-cdev-uaf.c`
- Purpose: helper binary for use-after-free regression tests against GPIO character-device FDs after destroying the backing `gpio-sim` chip.
- Important symbols/config: configfs paths `CONFIGFS_DIR`, setup helpers `create_chip/create_bank/enable_chip/open_chip`, and probe actions `test_poll`, `test_read`, `test_ioctl`. CLI matrix is `[chip|handle|event|req] [poll|read|ioctl]`, mapping to v1/v2 GPIO ioctls (`GPIO_GET_LINEHANDLE_IOCTL`, `GPIO_GET_LINEEVENT_IOCTL`, `GPIO_V2_GET_LINE_IOCTL`).
- Integration/risk/study: integrates with `gpio-sim` configfs and `/dev/gpiochip*`; success means post-destruction access returns safe failure (`ENODEV`) instead of crashing. `open_chip()` uses fixed-size path buffers and simple cleanup; it is test-only code, not hardened library code.

## `sources/bpf-next/tools/testing/selftests/gpio/gpio-cdev-uaf.sh`
- Purpose: shell driver for `gpio-cdev-uaf`, sequencing chip/handle/event/request UAF scenarios and reporting kselftest PASS/SKIP/FAIL.
- Important symbols/config: loads `gpio-sim`, ensures configfs is mounted, then runs the helper with all supported mode/action combinations.
- Integration/risk/study: depends on the compiled helper binary and root-level kernel facilities; unlike `gpio-aggregator.sh`, it does not do its own configfs cleanup because the helper owns lifecycle per run. Timing is minimal here; most semantics live in the C helper.

## `sources/bpf-next/tools/testing/selftests/gpio/gpio-chip-info.c`
- Purpose: tiny CLI to fetch `gpiochip_info` via `GPIO_GET_CHIPINFO_IOCTL` and print `name`, `label`, or `num-lines`.
- Important symbols/config: `struct gpiochip_info`, argument contract `gpio-chip-info <chip path> [name|label|num-lines]`, and direct `open()` + `ioctl()` flow.
- Integration/risk/study: used by shell tests as a stable bridge from configfs-created devices to kernel cdev state. Error handling is simple; unknown subcommands and ioctl/open failures terminate immediately.

## `sources/bpf-next/tools/testing/selftests/gpio/gpio-line-name.c`
- Purpose: CLI to fetch one line’s name from a GPIO chip using the v2 line-info ioctl.
- Important symbols/config: `struct gpio_v2_line_info`, `GPIO_V2_GET_LINEINFO_IOCTL`, parsing of numeric offset via `strtoul`.
- Integration/risk/study: complements `gpio-chip-info.c` in shell tests when validating aggregated/simulated line metadata. It only validates complete numeric parse; offset range checking is delegated to the kernel.

## `sources/bpf-next/tools/testing/selftests/gpio/gpio-mockup-cdev.c`
- Purpose: generic helper to drive GPIO mockup lines through cdev ABI v1 or v2, either reading input state or holding an output/bias configuration open.
- Important symbols/config: `request_line_v1/v2`, `get_value_v1/v2`, CLI flags `-l`, `-b`, `-s`, `-u`, and `wait_signal()` which keeps an output request alive until killed. It returns line values as process exit codes for read mode.
- Integration/risk/study: used heavily by shell tests to observe propagation between userspace GPIO ABI and debugfs/sysfs mock state. Test semantics rely on process lifetime, so callers commonly background it and kill it later; that makes races and signal handling part of the design.

## `sources/bpf-next/tools/testing/selftests/gpio/gpio-mockup-sysfs.sh`
- Purpose: overrides line access helpers from `gpio-mockup.sh` so the same test logic can exercise deprecated GPIO sysfs ABI instead of cdev.
- Important symbols/config: discovers mounted sysfs, computes global GPIO numbers from platform `base` files, and implements `get_line`, `set_line`, `release_line` via `/sys/class/gpio/{export,unexport}` and `active_low/direction/value`.
- Integration/risk/study: plugs into `gpio-mockup.sh` by replacing helper functions only; core module-load test flow stays shared. It assumes legacy sysfs GPIO support is built and available, and its global `sysfs_nr/sysfs_ldir` state means only one active line is modeled at a time.

## `sources/bpf-next/tools/testing/selftests/gpio/gpio-mockup.sh`
- Purpose: main kselftest for the `gpio-mockup` module, validating module parameter parsing, dynamic/manual range allocation, line functionality, bias/active-low behavior, and optional full/random coverage.
- Important symbols/config: CLI flags `-f/-r/-t/-v`, `insmod_test()` for range scenarios, overridable helpers `get_line/set_line/release_line`, and debugfs-backed mock validation through `$DEBUGFS/gpio-mockup/...`.
- Integration/risk/study: works with either cdev v2, deprecated cdev v1, or deprecated sysfs backend; `gpio-mockup-cdev` is the active userspace exerciser. Risks are mostly shell timing and environment sensitivity: requires root, mounted debugfs, and can skip full tests if `/dev/gpiochip0` already exists to avoid conflicts.

## `sources/bpf-next/tools/testing/selftests/gpio/gpio-sim.sh`
- Purpose: kselftest for `gpio-sim`, covering configfs chip/bank/line modeling, metadata export, immutability while live, line hogging, sysfs pull control, and basic functional behavior.
- Important symbols/config: configfs helpers around `create_chip/create_bank/set_label/set_num_lines/set_line_name`, cdev metadata helpers, and sysfs path synthesis for `sim_gpio*/pull` and `value`.
- Integration/risk/study: this script is foundational for other GPIO selftests because `gpio-aggregator.sh` uses `gpio-sim` as a backend. It validates both configfs control plane and runtime behavior; like the other shell tests it relies on fixed sleeps and exact sysfs naming.

## `sources/bpf-next/tools/testing/selftests/hid/Makefile`
- Purpose: builds HID selftests, including host-side test binaries (`hid_bpf`, `hidraw`), BPF objects/skeletons from `progs/*.c`, and a local `bpftool`/`libbpf` toolchain.
- Important symbols/config: `TEST_PROGS`, `TEST_GEN_PROGS`, `VMLINUX_BTF_PATHS`, `BPF_CFLAGS`, `CLANG_BPF_BUILD_RULE`, `BPF_OBJS`, `BPF_SKELS`, and the host/target split for cross-compiles via `HOST_BUILD_DIR`/`HOST_BPFOBJ`. `OVERRIDE_TARGETS := 1` replaces default `lib.mk` rules.
- Integration/risk/study: integration is deep with kernel build infrastructure, BTF availability, libbpf, and bpftool-generated skeletons. Main risk is environmental brittleness: missing `vmlinux`, unsupported BPF toolchain, or mismatched host/target setup will fail the build before tests run.

## `sources/bpf-next/tools/testing/selftests/hid/hid-apple.sh`
- Purpose: narrow wrapper selecting `test_apple_keyboard.py` and delegating execution to `run-hid-tools-tests.sh`.
- Important symbols/config: only `TARGET=test_apple_keyboard.py`.
- Integration/risk/study: all real logic is centralized in the shared runner and Python tests; this file exists to expose one kselftest entrypoint per HID scenario.

## `sources/bpf-next/tools/testing/selftests/hid/hid-core.sh`
- Purpose: wrapper selecting `test_hid_core.py`.
- Important symbols/config: exports `TARGET` then runs the common test runner.
- Integration/risk/study: behavior, dependencies, and skips come entirely from `run-hid-tools-tests.sh` and the Python suite.

## `sources/bpf-next/tools/testing/selftests/hid/hid-gamepad.sh`
- Purpose: wrapper selecting `test_gamepad.py`.
- Important symbols/config: `TARGET=test_gamepad.py`.
- Integration/risk/study: same thin dispatch role as the other per-suite shell launchers.

## `sources/bpf-next/tools/testing/selftests/hid/hid-ite.sh`
- Purpose: wrapper selecting `test_ite_keyboard.py`.
- Important symbols/config: `TARGET=test_ite_keyboard.py`.
- Integration/risk/study: no local logic beyond suite selection.

## `sources/bpf-next/tools/testing/selftests/hid/hid-keyboard.sh`
- Purpose: wrapper selecting `test_keyboard.py`.
- Important symbols/config: `TARGET=test_keyboard.py`.
- Integration/risk/study: another kselftest entry shim.

## `sources/bpf-next/tools/testing/selftests/hid/hid-mouse.sh`
- Purpose: wrapper selecting `test_mouse.py`.
- Important symbols/config: `TARGET=test_mouse.py`.
- Integration/risk/study: delegated execution model identical to the rest.

## `sources/bpf-next/tools/testing/selftests/hid/hid-multitouch.sh`
- Purpose: wrapper selecting `test_multitouch.py`.
- Important symbols/config: `TARGET=test_multitouch.py`.
- Integration/risk/study: no independent semantics.

## `sources/bpf-next/tools/testing/selftests/hid/hid-sony.sh`
- Purpose: wrapper selecting `test_sony.py`.
- Important symbols/config: `TARGET=test_sony.py`.
- Integration/risk/study: serves test discovery/invocation, not business logic.

## `sources/bpf-next/tools/testing/selftests/hid/hid-tablet.sh`
- Purpose: wrapper selecting `test_tablet.py`.
- Important symbols/config: `TARGET=test_tablet.py`.
- Integration/risk/study: same thin indirection layer.

## `sources/bpf-next/tools/testing/selftests/hid/hid-usb_crash.sh`
- Purpose: wrapper selecting `test_usb_crash.py`.
- Important symbols/config: `TARGET=test_usb_crash.py`.
- Integration/risk/study: likely aimed at regression coverage for crash paths, but this file only routes execution.

## `sources/bpf-next/tools/testing/selftests/hid/hid-wacom.sh`
- Purpose: wrapper selecting `test_wacom_generic.py`.
- Important symbols/config: `TARGET=test_wacom_generic.py`.
- Integration/risk/study: minimal launcher only.

## `sources/bpf-next/tools/testing/selftests/hid/hid_bpf.c`
- Purpose: C kselftest harness for HID-BPF, using a synthetic UHID device plus libbpf skeleton to validate struct_ops attachment, input/output/raw request interception, report-descriptor fixups, loop prevention, attach ordering, and detach/re-attach behavior.
- Important symbols/config: fixture `hid_bpf`, `load_programs()`/`LOAD_PROGRAMS`, `detach_bpf()`, and many focused `TEST_F` cases. `struct test_program` drives selective autoload, then the code locates struct_ops maps by stripping the `"hid_"` prefix from program names (`programs[i].name + 4`) and patches the first struct field `hid_id`.
- Integration/risk/study: depends on generated `hid.skel.h`, `hid_common.h`, libbpf, UHID/hidraw kernel support, and matching BPF maps/program names in `progs/hid.c`. Study the lifecycle carefully: open skeleton, enable chosen programs, disable autoattach for maps, `hid__load`, attach struct_ops maps manually, `hid__attach`, then interact through hidraw or `bpf_prog_test_run_opts`.

## `sources/bpf-next/tools/testing/selftests/hid/hid_common.h`
- Purpose: shared C test support for UHID/HIDRAW/HID-BPF tests, providing a report descriptor, UHID device lifecycle, event thread, sysfs discovery of HID IDs/hidraw nodes, and synchronization for output reports.
- Important symbols/config: `struct uhid_device`, global `rdesc` and `feature_data`, `setup_uhid()`, `uhid_start_listener()`, `get_hid_id()`, `open_hidraw()`, plus mutex/cond pairs `uhid_started_*` and `uhid_output_*`.
- Integration/risk/study: this header is the glue between userspace tests and kernel-created hidraw/UHID devices. Notable risk: `uhid_start_listener()` passes a stack `struct uhid_thread_args` to a new thread and relies on the thread consuming it before the function returns; that works only because the caller blocks on `UHID_START`, but it is still a fragile pattern worth scrutinizing.

## `sources/bpf-next/tools/testing/selftests/hid/hidraw.c`
- Purpose: C kselftest suite for hidraw semantics on a synthetic UHID device, with focus on revocation, read/write/poll behavior, descriptor/info ioctls, feature/input/output report ioctls, and ioctl validation errors.
- Important symbols/config: fixture `hidraw`, helper `close_hidraw()`, compatibility definition for `HIDIOCREVOKE`, and tests spanning `HIDIOCGRDESCSIZE`, `HIDIOCGRDESC`, `HIDIOCGRAWINFO`, `HIDIOCGFEATURE`, `HIDIOCSFEATURE`, `HIDIOCGINPUT`, `HIDIOCSINPUT`, `HIDIOCGOUTPUT`, `HIDIOCSOUTPUT`, and string ioctls.
- Integration/risk/study: depends on `hid_common.h` for UHID setup and output-report synchronization. The suite is useful ABI documentation because it encodes expected errno values for malformed ioctl number/type/direction bits and for revoked descriptors (`ENODEV`, `ENOTTY`, `EINVAL`, `EIO`).

## `sources/bpf-next/tools/testing/selftests/hid/progs/hid.c`
- Purpose: BPF program bundle used by `hid_bpf.c`, implementing multiple HID struct_ops handlers plus syscall-test entry points to exercise HID-BPF kernel hooks.
- Important symbols/config: exported state `callback_check`/`callback2_check`; struct_ops programs like `hid_first_event`, `hid_change_report_id`, `hid_rdesc_fixup`, filter/change/infinite-loop variants for raw requests and output reports; workqueue-based injection via `hmap`, `struct elem`, `wq_cb_sleepable`; and syscall programs `hid_user_*`.
- Integration/risk/study: naming is intentional: test code looks up struct_ops maps by program name minus `"hid_"`, so `hid_first_event` pairs with `first_event`, `hid_rdesc_fixup` with `rdesc_fixup`, etc. This file is the core behavior model for HID-BPF selftests; key study points are how `hid_bpf_get_data()` mutates packet buffers, when sleepable struct_ops are used (`?struct_ops.s/...`), and how recursive helper calls are used to validate loop prevention.

## `sources/bpf-next/tools/testing/selftests/hid/progs/hid_bpf_helpers.h`
- Purpose: local HID-BPF shim header defining BPF-visible HID structs/enums/kfunc prototypes in a way compatible with `vmlinux.h` and CO-RE.
- Important symbols/config: the pre-include macro renaming of kernel types/constants, `BPF_NO_KFUNC_PROTOTYPES`, local definitions of `enum hid_report_type`, `enum hid_class_request`, `struct hid_bpf_ctx`, `struct hid_bpf_ops`, `BPF_F_BEFORE`, and weak kfunc declarations like `hid_bpf_get_data`, `hid_bpf_hw_request`, `hid_bpf_try_input_report`, `bpf_wq_*`.
- Integration/risk/study: this header is ABI-sensitive: it exists because direct `vmlinux.h` exposure is insufficient or conflicting for HID-BPF tests. Study it as the contract layer between the BPF source and kernel-exported kfunc/struct_ops interfaces; any kernel layout drift would surface here first.

## `sources/bpf-next/tools/testing/selftests/hid/run-hid-tools-tests.sh`
- Purpose: shared shell runner for Python HID suites, with dependency probing and TAP output setup.
- Important symbols/config: `KSELFTEST_SKIP_TEST=4`, required Python modules `pytest`, `pytest_tap`, `hidtools`, optional `PYTEST_XDIST`, and `TARGET` defaulting to `.`.
- Integration/risk/study: this is the environment gatekeeper for all `hid-*.sh` launchers. It deliberately skips rather than fails when userland dependencies are absent, which keeps kernel selftests usable on minimally provisioned systems.

## `sources/bpf-next/tools/testing/selftests/hid/tests/__init__.py`
- Purpose: package marker so tooling such as `sphinx-apidoc` recognizes the `tests` directory as a Python package.
- Important symbols/config: no runtime symbols.
- Integration/risk/study: negligible operational role; mainly packaging/documentation hygiene.

## `sources/bpf-next/tools/testing/selftests/hid/tests/base.py`
- Purpose: high-level Python test framework for HID selftests built on `hidtools`, `libevdev`, and pytest; defines standard application matching, UHID test device wrappers, kernel module/HID-BPF loaders, and reusable test fixtures/assertions.
- Important symbols/config: `application_matches`, `UHIDTestDevice`, dataclasses `HidBpf`/`KernelModule`, `BaseTestCase.TestUhid`, `load_hid_bpfs()/unload_hid_bpfs()`, `HIDTestUdevRule`, and `check_taint` which asserts tests do not change `/proc/sys/kernel/tainted`.
- Integration/risk/study: central integration point for Python HID suites, bridging userland hidtools with kernel udev/HID-BPF behavior. The udev rule lifecycle is deliberately refcounted across nested fixtures; that subtle session/test layering is important to understand before changing setup behavior.

## `sources/bpf-next/tools/testing/selftests/hid/tests/base_device.py`
- Purpose: core Python device abstraction layer around `hidtools.uhid.UHIDDevice`, sysfs helpers, udev readiness tracking, evdev discovery, and device-property wrappers like LEDs/power supplies.
- Important symbols/config: `SysfsFile`, `LED`, `PowerSupply`, `HidReadiness`, `UdevHIDIsReady`, `EvdevMatch`, `EvdevDevice`, and `BaseDevice`. `UdevHIDIsReady` registers a shared pyudev monitor into hidtools’ polling loop, while `BaseDevice.input_nodes` spins a helper thread to dispatch UHID traffic while evdev nodes are opened.
- Integration/risk/study: this is the Python-side substrate that makes higher-level HID tests deterministic enough. Risks are concurrency-heavy: shared class-level monitor state, readiness bookkeeping keyed by HID ID, and extra dispatch threading to avoid kernel-side SET_REPORT stalls when opening evdev nodes.

## `sources/bpf-next/tools/testing/selftests/hid/tests/base_gamepad.py`
- Purpose: reusable Python model for synthetic gamepad/joystick devices, translating HID report fields into evdev expectations and generating reports/events with remembered state.
- Important symbols/config: `InvalidHIDCommunication`, `AxisMapping`, `BaseGamepad`, `JoystickGamepad`, `buttons_map`, `axes_map`, and `create_report()/event()`.
- Integration/risk/study: sits above `BaseDevice` and below specific gamepad tests, turning semantic inputs like button maps or stick coordinates into HID reports. Useful study point: state persistence is intentional, so unspecified fields remain at prior values unless explicitly overwritten.

## `sources/bpf-next/tools/testing/selftests/hid/tests/conftest.py`
- Purpose: pytest session plumbing for HID tests: version gating, udev-rule session scope, core-dump suppression, optional `systemd-udevd` startup, custom marker registration, and dynamic parametrization from installed HID kernel modules.
- Important symbols/config: `hidtools_version_check`, `udev_rules_session_setup`, `setup_rlimit`, `start_udevd`, `pytest_generate_tests`, and the `--udevd` option. `pytest_generate_tests` scans `/lib/modules/.../drivers/hid/*.ko` via `modinfo` aliases to derive USB VID/PID parameter sets.
- Integration/risk/study: this file makes the suite environment-aware and partly host-dependent. The dynamic module scan means coverage varies with the running kernel install; failures here are likely environment or packaging issues rather than device-logic bugs.
