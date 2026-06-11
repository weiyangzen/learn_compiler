# Research: sources/bpf-next/tools/testing/selftests/cpu-hotplug/cpu-on-off-test.sh

Source group: `group-004608-68bb70c93ffc`
Grouped report: `Docs/researches/groups/group-004608-68bb70c93ffc_research.md`

## `sources/bpf-next/tools/testing/selftests/cpu-hotplug/cpu-on-off-test.sh`
Purpose: shell selftest for sysfs CPU online/offline operations, either a limited single-CPU cycle or a full hotpluggable-set sweep. Important symbols/config: `prerequisite()`, `hotpluggable_*` helpers, expectation wrappers `online_cpu_expect_*` / `offline_cpu_expect_*`, `-a` for full-scope mode, and reliance on `$SYSFS/devices/system/cpu/*/online`. Dependencies: root, sysfs mounted, CPU hotplug support, and writable CPU online files. Integration role: functional smoke test for CPU hotplug ABI with minimal state tracking and kselftest skip semantics. Risks: uses backtick/word-splitting loops and unquoted paths; `taskset -p 01 $$` pins the script; preserves one CPU online by reserving `online_max`, which assumes highest online CPU is safely offlinable until skipped. Study notes: default mode tries to leave system state close to original by cycling only a small subset.
