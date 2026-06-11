# Research: sources/bpf-next/arch/powerpc/sysdev/cpm_gpio.c

Source group: `group-000852-435eea665e64`
Grouped report: `Docs/researches/groups/group-000852-435eea665e64_research.md`

## `sources/bpf-next/arch/powerpc/sysdev/cpm_gpio.c`
Registers a platform driver that turns OF-compatible CPM GPIO banks into gpiochips by dispatching to match-data helpers like `cpm1_gpiochip_add16()` or `cpm2_gpiochip_add32()`. It is a thin wrapper, so compatibility strings and helper selection are the main study points.
