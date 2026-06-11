# Research: sources/bpf-next/kernel/cgroup/legacy_freezer.c

Source group: `group-003909-a617b8f7e85b`
Grouped report: `Docs/researches/groups/group-003909-a617b8f7e85b_research.md`

## `sources/bpf-next/kernel/cgroup/legacy_freezer.c`
- Purpose: legacy cgroup v1 freezer controller, separate from the v2 freezer model and explicitly described as imperfect.
- Important symbols/configuration: `enum freezer_state_flags`, `struct freezer`, `freezer_mutex`, lifecycle hooks `freezer_css_online()/offline()/free()`, migration/fork hooks `freezer_attach()` and `freezer_fork()`, lazy state completion `update_if_frozen()`, recursive state change `freezer_change_state()`, interface files `state`, `self_freezing`, `parent_freezing`, subsystem `freezer_cgrp_subsys`.
- Dependencies: generic freezer APIs `freeze_task()` / `__thaw_task()`, CPU hotplug read lock, cgroup task iteration, RCU, static key `freezer_active`.
- Integration role: provides the old `freezer.state` interface and propagates parent-induced freezing via `CGROUP_FREEZING_PARENT`.
- Risks: state is updated lazily and may temporarily diverge from actual task states during migration; attach logic deliberately downgrades `FROZEN` to `FREEZING`; comments warn users toward `cgroup.freeze` on v2.
- Study notes: `CGROUP_FREEZING_SELF` vs `CGROUP_FREEZING_PARENT` is the key mental model; the root cgroup is treated as non-freezable.
