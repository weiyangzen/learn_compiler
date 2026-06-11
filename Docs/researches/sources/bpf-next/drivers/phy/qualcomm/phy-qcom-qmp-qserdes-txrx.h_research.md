# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-txrx.h

Source group: `group-002983-cd285c153a28`
Grouped report: `Docs/researches/groups/group-002983-cd285c153a28_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-txrx.h`
Purpose: generic/legacy TX and RX register map with broad coverage for early QMP PHYs, including legacy names not split by version. Important TX symbols cover common controls, drive/emphasis, BIST/PRBS/PWM, lane mode, and analog observation; RX symbols span a very wide UCDR/IDAC/EQ/jitter/PWM/PI/status surface. Dependency/integration role: baseline header for older drivers or common code that predates the per-version TXRX headers. Risks/study notes: like generic COM, this header is broader and older than the versioned variants; when both exist, the versioned header is safer because semantic drift across generations is substantial.
