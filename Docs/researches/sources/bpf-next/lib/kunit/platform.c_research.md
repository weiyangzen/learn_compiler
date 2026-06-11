# Research: sources/bpf-next/lib/kunit/platform.c

Source group: `group-003976-fbc963ef950f`
Grouped report: `Docs/researches/groups/group-003976-fbc963ef950f_research.md`

## `sources/bpf-next/lib/kunit/platform.c`
- Purpose: implements KUnit-managed allocation/registration helpers for platform devices and drivers, including probe-wait plumbing.
- Important symbols/configuration: `kunit_platform_device_alloc()`, `kunit_platform_device_add()`, `kunit_platform_device_prepare_wait_for_probe()`, `kunit_platform_driver_register()`, resource callbacks `kunit_platform_device_alloc_exit` / `kunit_platform_device_add_exit`, notifier `kunit_platform_device_probe_notify`.
- Dependencies/integration: wraps `platform_device_alloc/add/unregister`, `platform_driver_register/unregister`, KUnit resources/actions, and platform-bus notifiers using `BUS_NOTIFY_BOUND_DRIVER`.
- Risks/study notes: `kunit_platform_device_add()` rewrites the resource free hook to avoid double `platform_device_put()` after successful add; that transfer-of-ownership logic is the core subtlety here. Notifier registration is not checked for failure in this file.
