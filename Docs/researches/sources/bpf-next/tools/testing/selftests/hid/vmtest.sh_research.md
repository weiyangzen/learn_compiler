# Research: sources/bpf-next/tools/testing/selftests/hid/vmtest.sh

Source group: `group-004620-5efbfa558eab`
Grouped report: `Docs/researches/groups/group-004620-5efbfa558eab_research.md`

## `sources/bpf-next/tools/testing/selftests/hid/vmtest.sh`
- Purpose: VM harness for HID selftests, using `virtme-ng`/QEMU to boot a guest, optionally build the current kernel tree, and run `hid_bpf`, `hidraw`, and Python pytest suites inside the VM.
- Important symbols/config: constants for source-tree paths, guest SSH port, wait timing, logging, and test catalogs; user options include `-b` build, `-H/-p` remote build host/container, `-q` QEMU binary, `-s` guest shell, and `-v` verbosity.
- Core flow: `check_deps()`, `check_vng()`, optional `handle_build()`, `vm_start()`, `vm_wait_for_ssh()`, `vm_mount_bpffs()`, then per-test execution through `run_test()` which compares guest `dmesg` error/oops counts before and after.
- Guest execution: `vm_ssh()` wraps the virtme SSH config; `test_vm_hid_bpf`, `test_vm_hidraw`, and `test_vm_pytest` run binaries or `pytest ${SCRIPT_DIR}/tests` remotely and pipe output through prefixed logging helpers.
- Integration role: ties kernel source checkout, HID-BPF program builds, selftest binaries, and the Python HID test suite into a single VM-based kselftest-style entry point.
- Dependencies: `vng`, `qemu`, `busybox`, `pkill`, `ssh`, `pytest`, prebuilt `hid_bpf`/`hidraw`, and `ktap_helpers.sh`.
- Risks: heavy shell word-splitting/`eval` usage; fixed `/tmp` artifacts and background processes require careful cleanup; KTAP numbering appears off because results start at `ok 0`; remote-build assumptions are tightly coupled to `virtme-ng` version behavior.
