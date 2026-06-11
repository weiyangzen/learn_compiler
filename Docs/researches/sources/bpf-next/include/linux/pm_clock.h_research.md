# Research: sources/bpf-next/include/linux/pm_clock.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/pm_clock.h`
Purpose: PM-clock helper API for managing device clocks during PM transitions. Key symbols: `struct pm_clk_notifier_block`, runtime-PM helper macros, `pm_clk_*` management functions, and config-gated stubs. Integration role is letting subsystems/drivers register/manage clocks tied to device power state and optionally add bus notifiers. Risks/study: behavior changes substantially with `CONFIG_PM_CLK`/`CONFIG_HAVE_CLK`; the “no clocks” predicate inspects `dev->power.subsys_data`.
