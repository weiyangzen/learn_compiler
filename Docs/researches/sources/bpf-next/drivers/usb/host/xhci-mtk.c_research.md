# Research: sources/bpf-next/drivers/usb/host/xhci-mtk.c

Source group: `group-003439-829b55960094`
Grouped report: `Docs/researches/groups/group-003439-829b55960094_research.md`

## `sources/bpf-next/drivers/usb/host/xhci-mtk.c`
- Purpose: MediaTek xHCI platform driver implementing probe/remove, power sequencing, wakeup handling, PM hooks, and MTK-specific controller quirks on top of generic xHCI core.
- Important symbols/config: register bit definitions for IP power/port control, `enum ssusb_uwk_vers` for wakeup register layouts, quirk helpers `xhci_mtk_set_frame_interval()` and `xhci_mtk_rxfifo_depth_set()`, driver overrides via `xhci_mtk_overrides`, and DT properties such as `usb3-lpm-capable`, `usb2-lpm-disable`, `mediatek,u3p-dis-msk`, `mediatek,u2p-dis-msk`, `rx-fifo-depth`, `imod-interval-ns`, `wakeup-source`, `mediatek,syscon-wakeup`.
- Dependencies: generic xHCI core (`xhci_gen_setup`, `xhci_init_driver`, scheduler hooks from `xhci-mtk.h`), Linux PM/runtime PM, regulator/clock/reset frameworks, OF/syscon/regmap, wake IRQ helpers, and MMIO polling via `readl_poll_timeout`.
- Integration role: glues MTK SSUSB IP block to the USB host framework; probe enables regulators/clocks, optional reset, maps `"mac"` and optional `"ippc"` resources, installs HCD/shared HCD, enables wake IRQ, and wires suspend/resume to MTK host enable/disable plus syscon wakeup programming.
- Risks: sequencing is hardware-sensitive; failures around `pm_runtime_get_sync()` are not checked directly; wakeup logic depends on correct DT `syscon-wakeup` args/version; `platform_set_drvdata()` temporarily swaps USB2 HCD storage for MTK private data, so teardown assumptions matter.
- Study notes: trace the path `probe -> xhci_mtk_setup -> xhci_mtk_ssusb_config -> xhci_mtk_host_enable`; note MT8195-only frame interval workaround and pre-IPM-v1.6 RX FIFO workaround; runtime PM only actually suspends/resumes the IP if `device_may_wakeup(dev)`.
