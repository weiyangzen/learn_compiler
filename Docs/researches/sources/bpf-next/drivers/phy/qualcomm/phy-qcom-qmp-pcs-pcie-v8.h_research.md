# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-pcie-v8.h

Source group: `group-002982-df0ece8edb45`
Grouped report: `Docs/researches/groups/group-002982-df0ece8edb45_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-pcie-v8.h`
Purpose: v8 PCIe PCS offset definitions.

Important symbols/configuration:
- Power-state, TX/RX config, refclk, oscillator detect, Gen3/4 EQ and FOM config, pre-gain, sigdet level, elecidle delay, additional PCS TX/RX config words.

Dependencies/integration role:
- Supports `kaanapali`/QMP v8-based PCIe PHY configuration in the main driver.

Risks:
- Denser late-generation map increases chance of subtle tuning mismatches.

Study notes:
- This is the first visible PCIe PCS map here that clearly exposes Gen4 and protocol timing knobs together with v8-specific signal-detect controls.
