# Research: sources/bpf-next/include/soc/tegra/flowctrl.h

Source group: `group-003848-5dae3e15f13d`
Grouped report: `Docs/researches/groups/group-003848-5dae3e15f13d_research.md`

## `sources/bpf-next/include/soc/tegra/flowctrl.h`
This header exposes Tegra flow-controller register offsets, bit definitions, and a few helper APIs for CPU halt/suspend control. Important constants are the `FLOW_CTRL_*` CSR/halt bits and the SoC-specific WFE/WFI bitmap definitions (`TEGRA20_*`, `TEGRA30_*`); important functions are `flowctrl_read_cpu_csr()`, `flowctrl_write_cpu_csr()`, `flowctrl_write_cpu_halt()`, and the suspend enter/exit helpers gated by `CONFIG_SOC_TEGRA_FLOWCTRL`. It integrates with low-level CPU power-management and suspend code, not with BPMP. Risks are the usual MMIO bitfield risks: wrong CPU ID or SoC generation assumptions can program the wrong register layout; study the constants alongside the implementation/callers because the header alone does not describe serialization or locking.
