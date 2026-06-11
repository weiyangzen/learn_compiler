# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp.h

Source group: `group-002985-4889f7c5c280`
Grouped report: `Docs/researches/groups/group-002985-4889f7c5c280_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp.h`
- Purpose: umbrella QMP PHY register header that collects per-generation QSERDES/PCS register definitions and shared control-bit macros.
- Important symbols/config: includes generation-specific COM/TXRX/PCS headers from v2 through v8, plus PLL and shared-lane headers. Defines shared control bits such as `SW_RESET`, `SW_PWRDN`, `SERDES_START`, `PCS_START`, `PHYSTATUS`, autonomous-mode bits, and `IRQ_CLEAR`.
- Dependencies/integration: used by multiple Qualcomm PHY drivers to avoid duplicating common control semantics while keeping per-generation register offsets in separate headers.
- Risks/study notes: the file is purely declarative; behavioral differences are pushed into driver code and generation-specific headers. `PHYSTATUS` vs `PHYSTATUS_4_20` is an example where consumers must pick the right bit for the hardware generation.
