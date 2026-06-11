# Research: sources/bpf-next/drivers/media/cec/platform/s5p/s5p_cec.h

Source group: `group-002100-51e890370f96`
Grouped report: `Docs/researches/groups/group-002100-51e890370f96_research.md`

## `sources/bpf-next/drivers/media/cec/platform/s5p/s5p_cec.h`
- Purpose: shared private definitions for the Samsung S5P CEC driver.
- Important symbols: status bit masks (`CEC_STATUS_TX_*`, `CEC_STATUS_RX_*`), `enum cec_state`, and `struct s5p_cec_dev` containing adapter, clock, PMU regmap, IRQ, MMIO, TX/RX state, and current message buffer.
- Dependencies/integration: included by both main driver and low-level helper layer.
- Risks/study notes: header includes `"s5p_cec.h"` recursively; include guards make it harmless, but it is redundant and easy to misread.
