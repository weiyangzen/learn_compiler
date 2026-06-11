# Research: sources/bpf-next/include/linux/platform_data/max732x.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/max732x.h`
Purpose: simple platform-data for MAX732x GPIO expander. Key symbol: `struct max732x_platform_data { gpio_base; }`. Integration role is legacy static GPIO numbering. Risks/study: fixed `gpio_base` is legacy and conflicts with descriptor-based GPIO models.
