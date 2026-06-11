# Research: sources/bpf-next/tools/testing/selftests/dt/test_unprobed_devices.sh

Source group: `group-004614-881460e11e43`
Grouped report: `Docs/researches/groups/group-004614-881460e11e43_research.md`

## `sources/bpf-next/tools/testing/selftests/dt/test_unprobed_devices.sh`
Purpose: reports Devicetree nodes that are enabled, have a known compatible, but do not appear bound to a driver in sysfs. Important symbols: enumerates `/proc/device-tree` nodes with `compatible`, filters disabled subtrees via `status`, gathers bound OF fullnames from `/sys/devices/**/uevent`, and compares compatibles against `compatible_list` minus `compatible_ignore_list`. Dependencies: `ktap_helpers.sh`, generated `compatible_list`, running DT-based system. Integration role: cross-check between firmware description and driver bind state, reporting pass/fail/skip per node. Risks/study notes: string matching on `OF_FULLNAME` and compatible lists can produce false positives/negatives if sysfs naming or ignore lists lag reality.
