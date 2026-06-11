# Research: sources/bpf-next/drivers/gpu/drm/omapdrm/dss/hdmi4_cec.c

Source group: `group-001756-cfb12d76b6bf`
Grouped report: `Docs/researches/groups/group-001756-cfb12d76b6bf_research.md`

## `sources/bpf-next/drivers/gpu/drm/omapdrm/dss/hdmi4_cec.c`
- Purpose: OMAP4 HDMI CEC adapter implementation using the Linux CEC framework. Handles FIFO management, interrupt decoding, logical address programming, and transmit/receive paths.
- Important symbols: `hdmi4_cec_irq`, `hdmi_cec_received_msg`, `hdmi_cec_clear_tx_fifo`, `hdmi_cec_clear_rx_fifo`, `hdmi_cec_adap_enable`, `hdmi_cec_adap_log_addr`, `hdmi_cec_adap_transmit`, `hdmi4_cec_init`, `hdmi4_cec_set_phys_addr`.
- Dependencies: `cec_adapter` framework, HDMI core/WP register accessors, and core power helpers (`hdmi4_core_enable`/`disable`).
- Integration role: subordinate feature module invoked from the HDMI top-half IRQ (`hdmi_irq_handler`) and bound into the HDMI core during component bind. It depends on WP clock gating and core power being managed correctly.
- Risks: several FIFO clear/wait loops are busy-polling with fixed retry counts; transmit and receive operate directly on hardware FIFOs with minimal abstraction; CEC enable path also touches wrapper clocking and global IRQ mask state.
- Study notes: understand enable/disable first, then IRQ completion semantics. `cec_transmit_done()` status mapping shows how hardware interrupt bits are translated to framework-visible outcomes.
