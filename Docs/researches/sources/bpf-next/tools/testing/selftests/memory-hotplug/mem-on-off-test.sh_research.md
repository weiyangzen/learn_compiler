# Research: sources/bpf-next/tools/testing/selftests/memory-hotplug/mem-on-off-test.sh

Source group: `group-004633-46255d57cf29`
Grouped report: `Docs/researches/groups/group-004633-46255d57cf29_research.md`

## `sources/bpf-next/tools/testing/selftests/memory-hotplug/mem-on-off-test.sh`
Purpose: end-to-end shell test for memory hotplug online/offline operations and notifier error injection.

Important symbols/configuration: discovers hotpluggable memory blocks via sysfs; helpers for state transitions and expected success/failure; CLI options `-e`, `-p`, `-r`; extra test phase loads `memory-notifier-error-inject` and writes debugfs action error codes.

Dependencies: sysfs memory hotplug interface, debugfs notifier-error-inject module, root privileges, `modprobe`, `bc`.

Integration role: functional/system test for both normal memory block transitions and rollback behavior when notifiers inject failures.

Risks: heavily environment-dependent; random selection in notifier tests can make coverage non-deterministic; shell quoting/globbing is loose; online/offline actions mutate live system memory state.

Study notes: useful map of user-visible kernel interfaces for memory hotplug: `/sys/devices/system/memory/*/state`, `removable`, and notifier debugfs controls.
