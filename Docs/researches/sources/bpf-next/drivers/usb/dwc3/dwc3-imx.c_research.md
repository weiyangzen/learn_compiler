# Research: sources/bpf-next/drivers/usb/dwc3/dwc3-imx.c

Source group: `group-003410-cf2dcc4ea692`
Grouped report: `Docs/researches/groups/group-003410-cf2dcc4ea692_research.md`

## `sources/bpf-next/drivers/usb/dwc3/dwc3-imx.c`
- Purpose: NXP i.MX glue driver handling blkctl/glue MMIO programming, wakeup IRQs, autosuspend policy hooks, clock management, software properties, and PM coordination with full-reinit semantics.
- Important symbols/config: `struct dwc3_imx`, glue register programming in `dwc3_imx_configure_glue`, wakeup control via `USB_WAKEUP_CTRL`, PM helpers `dwc3_imx_suspend/resume`, glue callback `dwc3_imx_pre_set_role`, software node with `xhci-missing-cas-quirk` and `xhci-skip-phy-init-quirk`.
- Dependencies: clocks, IRQs, runtime PM, platform MMIO resources named `blkctl`, optional `glue`, and `core`, plus generic DWC3 PM/core APIs.
- Integration role: wraps the common core with i.MX-specific port-power polarity/permanent-attach configuration and an out-of-band wakeup interrupt path that interacts with runtime suspend differently for host and device roles.
- Risks: wakeup flow depends on wrapper registers plus an extra IRQ state machine (`pm_suspended`, `wakeup_pending`); the driver injects `needs_full_reinit = true`, so resume behavior assumes core context may be lost; host autosuspend is intentionally disabled via glue callback to avoid a connection-detection gap.
- Study notes: this file shows a more invasive glue integration than Exynos/generic-plat because it actively influences core PM policy through `glue_ops` and software properties, not just clocks/resets.
