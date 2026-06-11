# Research: sources/bpf-next/drivers/mfd/omap-usb-tll.c

Source group: `group-002293-768efe520d25`
Grouped report: `Docs/researches/groups/group-002293-768efe520d25_research.md`

## `sources/bpf-next/drivers/mfd/omap-usb-tll.c`
- Purpose: companion TLL driver for OMAP USB host, owning the TLL register block and exported helpers used by the host core to configure/clock TLL channels.
- Important symbols/config: `struct usbtll_omap` stores mapped base and flexible `ch_clk[]`; `omap_usb_mode_needs_tll()` decides whether a port requires TLL; `ohci_omap3_fslsmode()` translates OHCI port-mode enums into `FSLSMODE` field values.
- Dependencies: platform driver + runtime PM + clk APIs, `usb-omap` pdata, and exported symbols consumed by `omap-usb-host.c`.
- Integration role: probe detects TLL revision to choose channel count, prepares per-channel clocks, and publishes a process-global `tll_dev`; `omap_tll_init()` programs shared/channel registers, while `omap_tll_enable()`/`omap_tll_disable()` gate per-channel clocks around host runtime resume/suspend.
- Risks: design is singleton/global via `tll_dev`, so it assumes one active TLL instance; `omap_tll_enable()` does `pm_runtime_get_sync()` but leaves the matching `put` to `omap_tll_disable()`, so caller pairing is critical; exported helpers do not propagate clock-enable failures back to callers.
- Study notes: HSIC setup intentionally reuses UTMI/TLL channel programming; the driver is registered with `fs_initcall()` so it is available before the USBHS core probes.
