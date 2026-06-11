# Research: sources/bpf-next/tools/power/cpupower/bindings/python/test_raw_pylibcpupower.py

Source group: `group-004564-939cbf174f10`
Grouped report: `Docs/researches/groups/group-004564-939cbf174f10_research.md`

## `sources/bpf-next/tools/power/cpupower/bindings/python/test_raw_pylibcpupower.py`
Purpose: ad hoc smoke test/example for the Python bindings.

Important symbols/configuration: exercises `cpuidle_state_count`, `cpuidle_state_disable`, `cpuidle_is_state_disabled`, and `get_cpu_topology()`; uses Python `match` to interpret return codes.

Dependencies: generated module `raw_pylibcpupower`, kernel cpuidle/sysfs support, often root for state toggling.

Integration role: demonstrative consumer validating that basic binding calls work.

Risks/study notes: it mutates C-state state on the local machine; not structured as an automated test framework; behavior varies widely on VMs and systems without cpuidle write support.
