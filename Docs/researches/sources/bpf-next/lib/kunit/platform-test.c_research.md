# Research: sources/bpf-next/lib/kunit/platform-test.c

Source group: `group-003976-fbc963ef950f`
Grouped report: `Docs/researches/groups/group-003976-fbc963ef950f_research.md`

## `sources/bpf-next/lib/kunit/platform-test.c`
- Purpose: tests KUnit wrappers around `platform_device` / `platform_driver` lifecycle and probe synchronization.
- Important symbols/configuration: `kunit_platform_device_alloc_test`, `kunit_platform_device_add_test`, `kunit_platform_device_add_twice_fails_test`, `kunit_platform_device_add_cleans_up`, `kunit_platform_driver_register_test`, `kunit_platform_device_prepare_wait_for_probe_completes_when_already_probed`; suites `kunit_platform_device_suite` and `kunit_platform_driver_suite`.
- Dependencies/integration: depends on `linux/platform_device.h`, `kunit/platform_device.h`, completions, `bus_find_device()`, and normal platform-bus probe behavior.
- Risks/study notes: cleanup/refcount testing is indirect; the comments explicitly note that refcount underflow cannot be asserted directly, only inferred by device disappearance and absence of crashes.
