# Research: sources/bpf-next/tools/testing/selftests/rcutorture/configs/scf/ver_functions.sh

Source group: `group-004664-696fda081530`
Grouped report: `Docs/researches/groups/group-004664-696fda081530_research.md`

## `sources/bpf-next/tools/testing/selftests/rcutorture/configs/scf/ver_functions.sh`
Purpose: builds boot parameters for `scftorture`, including optional CPU-hotplug toggles and standard shutdown/stat settings.

Important symbols/configuration: `scftorture_param_onoff()` adds `scftorture.onoff_interval=1000` and `onoff_holdoff=30` when config implies hotplug. `per_version_boot_params()` adds `stat_interval=15`, `shutdown_secs`, and `verbose=1`.

Dependencies/integration: depends on unseen `bootparam_hotplug_cpu` and `configfrag_hotplug_cpu`, mirroring the `rcu` variant.

Risks: same shell quoting and helper-coupling issues as the other config helpers.

Study notes: `scftorture` uses much larger on/off interval than `locktorture`, which hints that its hotplug disturbance is intended to be less aggressive.
