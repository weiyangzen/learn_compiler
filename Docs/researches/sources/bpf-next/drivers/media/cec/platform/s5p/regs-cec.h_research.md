# Research: sources/bpf-next/drivers/media/cec/platform/s5p/regs-cec.h

Source group: `group-002100-51e890370f96`
Grouped report: `Docs/researches/groups/group-002100-51e890370f96_research.md`

## `sources/bpf-next/drivers/media/cec/platform/s5p/regs-cec.h`
- Purpose: register map and bit definitions for Samsung/Exynos CEC block plus one PMU register used to program the PHY divider.
- Important symbols: register offsets like `S5P_CEC_TX_CTRL`, `S5P_CEC_RX_BUFF0`, `S5P_CEC_IRQ_MASK`; bits like `S5P_CEC_IRQ_TX_DONE`, `S5P_CEC_TX_CTRL_START`, `S5P_CEC_RX_CTRL_ENABLE`; PMU offset `EXYNOS_HDMI_PHY_CONTROL`.
- Integration role: shared ABI for both low-level control code and main driver state machine.
- Study notes: TX/RX data buffers are 32-bit spaced; RX filter control/threshold registers exist separately.
