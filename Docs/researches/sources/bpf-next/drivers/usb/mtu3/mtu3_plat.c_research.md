# Research: sources/bpf-next/drivers/usb/mtu3/mtu3_plat.c

Source group: `group-003445-66b9937aaa37`
Grouped report: `Docs/researches/groups/group-003445-66b9937aaa37_research.md`

## `sources/bpf-next/drivers/usb/mtu3/mtu3_plat.c`
- Purpose: platform-driver entry point for MTU3, handling resource discovery, clocks/regulators/PHYs, power management, DR mode selection, submodule init, and suspend/resume orchestration.
- Important symbols: `ssusb_check_clocks`, PHY/resource init helpers, `get_ssusb_rscs`, `mtu3_probe`, `mtu3_remove`, `mtu3_suspend_common`, `mtu3_resume_common`, and `mtu3_pm_ops`.
- Dependencies/integration: ties together host, gadget, and DR switch modules; uses device tree properties (`phys`, wakeup syscon, port masks, `usb-role-switch`, `enable-manual-drd`, `extcon`), runtime PM, wake IRQ support, and debugfs root setup.
- Risks/study notes: probe order matters: resources, debugfs root, runtime PM, controller reset, then role-specific init; `dr_mode` may be overridden by compile-time-only host/gadget configs; suspend waits for controller IP sleep before powering off PHYs/clocks, and resumes must re-enable clocks/PHYs before role-specific restart.
