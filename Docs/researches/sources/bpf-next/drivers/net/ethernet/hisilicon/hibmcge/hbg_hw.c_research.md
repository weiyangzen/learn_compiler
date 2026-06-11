# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hibmcge/hbg_hw.c

Source group: `group-002461-5c1f2d9e0b5a`
Grouped report: `Docs/researches/groups/group-002461-5c1f2d9e0b5a_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hibmcge/hbg_hw.c`
- Purpose: low-level MMIO programming for `hibmcge`: device-spec discovery, event handshakes, IRQ masking/ack, MTU/frame sizing, MAC/link control, pause/filter programming, FIFO thresholds, TX/RX descriptor submission, and initial hardware configuration.
- Important symbols: `hbg_hw_event_notify()` waits for firmware/spec validity; `hbg_hw_dev_specs_init()` fills `priv->dev_specs`; `hbg_hw_set_mtu()`, `hbg_hw_adjust_link()`, `hbg_hw_set_pause_enable()`, `hbg_hw_set_mac_filter_enable()`, and `hbg_hw_init()` are the main control primitives.
- Dependencies/integration: built on raw register macros from `hbg_reg.h` and accessor helpers from `hbg_hw.h`; consumed by main, MDIO, IRQ, txrx, ethtool, debugfs, and reset code.
- Risks/study notes: several settings encode hardware quirks, notably the MTU-dependent `BRUST_LENGTH` bit and minimum/rounded PCU frame length; `hbg_hw_adjust_link()` can schedule NP-link repair if MAC link-up polling times out.
