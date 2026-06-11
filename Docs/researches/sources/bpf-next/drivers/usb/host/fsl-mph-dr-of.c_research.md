# Research: sources/bpf-next/drivers/usb/host/fsl-mph-dr-of.c

Source group: `group-003433-5105d09b5672`
Grouped report: `Docs/researches/groups/group-003433-5105d09b5672_research.md`

## `sources/bpf-next/drivers/usb/host/fsl-mph-dr-of.c`
- Purpose: OF/platform glue that instantiates Freescale USB2 host/dual-role/peripheral child platform devices from a device tree node.
- Important symbols/config: `struct fsl_usb2_dev_data`, `dr_mode_data[]`, `get_dr_mode_data()`, `determine_usb_phy()`, `fsl_usb2_device_register()`, `usb_get_ver_info()`, `fsl_usb2_mph_dr_of_probe()`, `fsl_usb2_mph_dr_of_remove()`. DT properties include `dr_mode`, `phy_type`, `port0`, `port1`, `fsl,invert-drvvbus`, `fsl,invert-pwr-fault`, several `fsl,usb-erratum-*`, and `phy-clk-valid`.
- Dependencies: `struct fsl_usb2_platform_data` from Freescale platform headers, OF matching, child `platform_device` registration, DMA mask setup, and optional MPC512x clock/sysif init hooks.
- Integration role: not an HCD itself; it is the factory that interprets DT configuration and spawns the actual controller drivers (`fsl-ehci`, `fsl-usb2-otg`, `fsl-usb2-udc`) with populated platform data.
- Risks/study notes: child IDs come from a static `idx` incremented per probed parent, so lifetime/order assumptions matter. Probe uses multiple compatibility/version branches and several property spellings include both comma and underscore forms; review exact DT bindings when diagnosing mismatches.
