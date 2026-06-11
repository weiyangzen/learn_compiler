# Research: sources/bpf-next/include/dt-bindings/clock/nvidia,tegra264.h

Source group: `group-003724-13de8820544c`
Grouped report: `Docs/researches/groups/group-003724-13de8820544c_research.md`

## `sources/bpf-next/include/dt-bindings/clock/nvidia,tegra264.h`
Purpose: device-tree clock ID ABI for Tegra264; consumers pass these numeric IDs to the Tegra clock controller driver. Symbols cover a very large SoC-wide namespace: PLLs, NAFLLs, display/SOR/DP paths, audio/I2S, EQOS/MGBE, UFS/MPHY/XUSB, PCIe lane clocks, GPU, BPMP/AON, and reset-adjacent reference clocks. Dependency/integration: included by Tegra264 DTS/DTSI and matching clock driver code, so numeric stability matters more than naming polish. Risks/study notes: there is a numbering gap from `449` to `459`, which may be intentional reserve space but is worth checking against the driver; this file is effectively the public ABI for all Tegra264 clock specifiers.
