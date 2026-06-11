# Research: sources/bpf-next/drivers/media/platform/synopsys/hdmirx/snps_hdmirx.c

Source group: `group-002218-53ab060c0199`
Grouped report: `Docs/researches/groups/group-002218-53ab060c0199_research.md`

## `sources/bpf-next/drivers/media/platform/synopsys/hdmirx/snps_hdmirx.c`
Main Synopsys/RK3588 HDMI RX controller driver: it exposes a V4L2 capture device, manages hotplug, EDID, DV timings, pixel-format detection, DMA programming, IRQ handling, workqueues for hotplug/resolution changes, and hands CEC registration to the companion file. Important symbols are `snps_hdmirx_dev`, `hdmirx_stream`, the large register-programming helpers (`hdmirx_phy_config`, `hdmirx_controller_init`, `hdmirx_dma_config`), VB2 ops, and the delayed-work state machine around `hdmirx_plugin()/plugout()/wait_signal_lock()`. Dependencies are heavy: Rockchip syscon/regmap, GPIO HPD detection, reset/clock control, V4L2/VB2/CEC frameworks, and the register ABI from `snps_hdmirx.h`. Notable risks are the amount of timing-sensitive sequencing and concurrent state transitions, ignored return from `hdmirx_enable(dev)` in probe, dependence on an optional-looking HPD GPIO that is later treated as required for IRQ setup, and several helpers returning plain `-1` instead of standard errno values.
