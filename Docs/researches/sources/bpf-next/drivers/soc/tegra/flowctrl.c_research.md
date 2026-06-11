# Research: sources/bpf-next/drivers/soc/tegra/flowctrl.c

Source group: `group-003294-d20f7a4b1493`
Grouped report: `Docs/researches/groups/group-003294-d20f7a4b1493_research.md`

## `sources/bpf-next/drivers/soc/tegra/flowctrl.c`
- Purpose/integration: Low-level Tegra flow-controller access layer used for CPU suspend/power-gating control on older Tegra SoCs; exports CSR read/write helpers and suspend enter/exit programming.
- Key details/risks: `flowctrl_offset_*` arrays map per-CPU register offsets, `tegra_flowctrl_init()` early-maps the MMIO block (with a hardcoded 32-bit fallback address), and `flowctrl_cpu_suspend_enter/exit()` program WFI/WFE behavior differently across Tegra20/30/114/124. Risks are fixed-size 4-CPU tables, hardcoded legacy fallback mapping, and delicate chip-specific suspend semantics where a wrong bitmap can hang cores.
