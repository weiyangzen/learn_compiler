# Research: sources/bpf-next/tools/testing/selftests/rcutorture/configs/lock/ver_functions.sh

Source group: `group-004664-696fda081530`
Grouped report: `Docs/researches/groups/group-004664-696fda081530_research.md`

## `sources/bpf-next/tools/testing/selftests/rcutorture/configs/lock/ver_functions.sh`
Purpose: supplies locktorture-specific boot parameter composition for config fragments. It adapts generic config/bootarg input into the per-kernel locktorture module arguments.

Important symbols/configuration: `locktorture_param_onoff()` conditionally adds `locktorture.onoff_interval=3` and `locktorture.onoff_holdoff=30` when CPU hotplug is enabled in config but not already present in bootargs. `per_version_boot_params()` always adds `stat_interval=15`, `shutdown_secs`, and `verbose=1`.

Dependencies/integration: depends on external helpers `bootparam_hotplug_cpu` and `configfrag_hotplug_cpu`, which are referenced but not shown. Intended to be sourced by other rcutorture tooling when composing kernel command lines.

Risks: shell backtick substitution flattens whitespace and makes quoting brittle. The hotplug detection semantics fully depend on the unseen helper implementations.

Study notes: this file is tiny but important because it centralizes per-suite parameter policy instead of duplicating bootarg literals in runners.
