# Research: sources/bpf-next/tools/testing/selftests/hid/tests/conftest.py

Source group: `group-004617-5803f7c41d8a`
Grouped report: `Docs/researches/groups/group-004617-5803f7c41d8a_research.md`

## `sources/bpf-next/tools/testing/selftests/hid/tests/conftest.py`
- Purpose: pytest session plumbing for HID tests: version gating, udev-rule session scope, core-dump suppression, optional `systemd-udevd` startup, custom marker registration, and dynamic parametrization from installed HID kernel modules.
- Important symbols/config: `hidtools_version_check`, `udev_rules_session_setup`, `setup_rlimit`, `start_udevd`, `pytest_generate_tests`, and the `--udevd` option. `pytest_generate_tests` scans `/lib/modules/.../drivers/hid/*.ko` via `modinfo` aliases to derive USB VID/PID parameter sets.
- Integration/risk/study: this file makes the suite environment-aware and partly host-dependent. The dynamic module scan means coverage varies with the running kernel install; failures here are likely environment or packaging issues rather than device-logic bugs.
