# Research: sources/bpf-next/drivers/clk/keystone/Kconfig

Source group: `group-001106-5e0fd25eddf2`
Grouped report: `Docs/researches/groups/group-001106-5e0fd25eddf2_research.md`

## `sources/bpf-next/drivers/clk/keystone/Kconfig`
- Kconfig surface for Keystone/K3-related clock drivers: legacy `COMMON_CLK_KEYSTONE`, firmware-backed `TI_SCI_CLK`, optional `TI_SCI_CLK_PROBE_FROM_FW`, and `TI_SYSCON_CLK`.
- Integration note: unlike Ingenic, these are mostly `tristate` and split along legacy PSC/PLL, TI SCI firmware, and syscon-gate paths; the explicit warning in `TI_SCI_CLK_PROBE_FROM_FW` is important because it trades coverage/debuggability for boot-time cost.
