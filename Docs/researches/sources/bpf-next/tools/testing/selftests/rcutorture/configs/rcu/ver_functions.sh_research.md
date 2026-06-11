# Research: sources/bpf-next/tools/testing/selftests/rcutorture/configs/rcu/ver_functions.sh

Source group: `group-004664-696fda081530`
Grouped report: `Docs/researches/groups/group-004664-696fda081530_research.md`

## `sources/bpf-next/tools/testing/selftests/rcutorture/configs/rcu/ver_functions.sh`
Purpose: supplies rcutorture-specific boot parameter defaults, adding safety/verbosity parameters only when absent. It is the richest of the visible `ver_functions.sh` variants.

Important symbols/configuration: `rcutorture_param_n_barrier_cbs()` injects `rcutorture.n_barrier_cbs=4`; `rcutorture_param_onoff()` adds CPU hotplug timing knobs; `rcutorture_param_stat_interval()` defaults stats to 15 seconds. `per_version_boot_params()` also adds `shutdown_secs`, `test_no_idle_hz=1`, and `verbose=1`.

Dependencies/integration: like the lock variant, depends on `bootparam_hotplug_cpu` and `configfrag_hotplug_cpu`. It is likely consumed during scenario bootarg generation rather than at runtime.

Risks: presence checks are simple `grep` substring matches, so malformed or commented strings could still suppress defaults. The defaults encode behavioral policy, so changing them affects many scenarios indirectly.

Study notes: the design is “append missing defaults, preserve explicit user settings”, which is the right pattern for config fragments.
