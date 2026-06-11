# Research: sources/bpf-next/drivers/media/test-drivers/vivid/vivid-cec.c

Source group: `group-002236-23487267c2c7`
Grouped report: `Docs/researches/groups/group-002236-23487267c2c7_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-cec.c`
- Purpose: CEC emulation for vivid’s HDMI topology, including bus arbitration, destination discovery, transmit completion timing, and a few test-oriented receive behaviors.
- Important symbols/config: `find_dest_adap`, `xfer_ready`, `adjust_sfts`, `vivid_cec_bus_thread`, `vivid_cec_adap_transmit`, `vivid_received`, `vivid_cec_adap_ops`, `vivid_cec_alloc_adap`; timing constants `CEC_START_BIT_US`, `CEC_DATA_BIT_US`, `CEC_MARGIN_US`.
- Dependencies/integration/risk: depends on `media/cec.h`, vivid HDMI routing globals, per-device `xfers[]`, waitqueues, spinlocks, and CEC adapters allocated/registered from `vivid-core.c`. Risks: bus arbitration is deliberately simplified, one pending transfer slot is keyed by initiator address, and receive behavior includes vivid-specific test hooks rather than full device emulation.
