# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-pcie-v6_20.h

Source group: `group-002982-df0ece8edb45`
Grouped report: `Docs/researches/groups/group-002982-df0ece8edb45_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-pcie-v6_20.h`
Purpose: v6.20 PCIe PCS offset definitions.

Important symbols/configuration:
- Power-state, combined TX/RX config, endpoint refclk, oscillator detect, EQ config, Gen3/4 RXEQ eval, RX margining, FOM EQ config.

Dependencies/integration role:
- Central to `sm8550`, `sm8650`, `x1e80100` Gen4 x2 programming.

Risks:
- Typo-like macro `OSC_DTCT_ATCIONS` is baked into API surface; downstream code must mirror it.

Study notes:
- Strongly tied to Gen4 tuning and receiver margining support.
