# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun9i-a80-usb.c

Source group: `group-001189-cb04468c7e98`
Grouped report: `Docs/researches/groups/group-001189-cb04468c7e98_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun9i-a80-usb.c`
Purpose: CCU driver for the A80 USB clock/reset island. Important symbols/config: uses `SUNXI_CCU_GATE_DATA` with firmware parent names (`hosc`, `bus`) instead of string parent names, exposes HCI/OHCI/PHY/HSIC gates, defines reset bits in the same small register window, and enables the `"bus"` clock in probe before registration. Dependencies/integration: integrates through `devm_clk_get("bus")` and `devm_sunxi_ccu_probe`; parent resolution is DT-data based. Risks/study notes: there is no explicit reset-control handshake in probe, so reset exposure is entirely delegated to the registered reset controller for downstream users.
