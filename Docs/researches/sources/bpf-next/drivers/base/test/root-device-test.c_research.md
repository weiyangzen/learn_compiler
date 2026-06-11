# Research: sources/bpf-next/drivers/base/test/root-device-test.c

Source group: `group-001058-bb614553469c`
Grouped report: `Docs/researches/groups/group-001058-bb614553469c_research.md`

## `sources/bpf-next/drivers/base/test/root-device-test.c`
- Purpose: KUnit coverage for devm teardown on root devices (bus-less devices).
- Important symbols/config: `root_device_devm_*` tests, `devm_device_action`, `devm_put_device_action`, `RELEASE_TIMEOUT_MS`.
- Dependencies: root device registration APIs, devm actions, waitqueues, KUnit.
- Integration role: complements the platform-device tests by validating the same lifetime rules on devices without a bus/probe path.
- Risks/study notes: also timeout-driven; scope is limited to teardown and extra-reference behavior.
