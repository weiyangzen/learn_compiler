# Research: sources/bpf-next/arch/hexagon/kernel/reset.c

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/hexagon/kernel/reset.c`
Purpose: machine restart/poweroff hooks. Key items: `machine_power_off()` stops other CPUs and calls `__vmstop`; `machine_halt()` and `machine_restart()` are empty; `pm_power_off` exported as NULL. Dependencies/integration: reboot subsystem hooks. Risks/study: restart/halt are stubs, so only poweroff has behavior here.
