# Research: sources/bpf-next/drivers/media/cec/platform/meson/ao-cec.c

Source group: `group-002100-51e890370f96`
Grouped report: `Docs/researches/groups/group-002100-51e890370f96_research.md`

## `sources/bpf-next/drivers/media/cec/platform/meson/ao-cec.c`
- Purpose: earlier Meson AO CEC controller driver for GX-class hardware using direct MMIO instead of regmap abstractions. It manually serializes subregister access through `CEC_RW_REG`.
- Important symbols: `meson_ao_cec_device`, `meson_ao_cec_wait_busy`, `meson_ao_cec_clear`, `meson_ao_cec_arbit_bit_time_set`, `meson_ao_cec_irq_tx`, `meson_ao_cec_irq_rx`, `meson_ao_cec_adap_enable`.
- Dependencies/integration: platform MMIO/IRQ/clock/reset, CEC core/notifier. Probe requires `"core"` clock and HDMI phandle; adapter is limited to one logical address in `cec_allocate_adapter(..., 1)`.
- Risks: `meson_ao_cec_irq_thread()` unconditionally calls `meson_ao_cec_irq_rx()` even if RX status bit is not set, relying on internal guards. `adap_transmit` ignores `attempts`; only signal-free-time timing tables are configured during enable. Busy-wait loops and `udelay()` usage make timing assumptions explicit.
- Study notes: this controller uses many byte-addressed timing registers and explicit buffer clear/ack commands. TX status mapping is hardware-specific: `TX_BUSY` becomes arbitration lost, `TX_IDLE` becomes low-drive, `TX_ERROR` becomes NACK.
