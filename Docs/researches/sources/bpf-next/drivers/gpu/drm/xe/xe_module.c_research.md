# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_module.c

Source group: `group-001840-0e26f3e08653`
Grouped report: `Docs/researches/groups/group-001840-0e26f3e08653_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_module.c`
- Purpose: top-level module setup/teardown and module-parameter registration for the Xe driver.
- Important symbols/configuration: global `xe_modparam` defaults, many `module_param_named[_unsafe]` definitions (`force_execlist`, firmware paths, `max_vfs`, `wedged_mode`, `svm_notifier_size`), `init_funcs[]` ordered initialization list, `xe_init()` unwind-on-failure loop, and `xe_exit()` reverse-order teardown.
- Dependencies/integration/risks: orchestrates configfs, HW fence, sched-job module init, PCI registration, observation sysctl, and PM module init; the init ordering and unwind behavior are the key integration details.
