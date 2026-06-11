# Research: sources/bpf-next/drivers/base/test/platform-device-test.c

Source group: `group-001058-bb614553469c`
Grouped report: `Docs/researches/groups/group-001058-bb614553469c_research.md`

## `sources/bpf-next/drivers/base/test/platform-device-test.c`
- Purpose: KUnit coverage for platform-device devm teardown behavior and null-node match helpers.
- Important symbols/config: `platform_device_devm_*` tests, `fake_driver`/`fake_probe`, `platform_device_find_by_null_test`, `RELEASE_TIMEOUT_MS`.
- Dependencies: platform bus/device APIs, devm actions, waitqueues, OF/bus match helpers, KUnit resource wrappers.
- Integration role: validates that managed actions run for both probed and unprobed platform devices, even when an extra device ref is held.
- Risks/study notes: tests are timeout-based and assume release/probe completes within 100 ms; they verify API behavior around NULL OF/fwnode/ACPI inputs, not hardware paths.
