# Research: sources/bpf-next/drivers/usb/host/ehci-brcm.c

Source group: `group-003431-0b76196b8105`
Grouped report: `Docs/researches/groups/group-003431-0b76196b8105_research.md`

## `sources/bpf-next/drivers/usb/host/ehci-brcm.c`
- Purpose: Broadcom STB EHCI platform driver with custom reset programming and a resume/SOF-alignment workaround in root-hub control.
- Important symbols/config: `brcm_priv` holds optional clock; `ehci_brcm_hub_control()` intercepts `GetPortStatus` during resume to align clearing of `PORT_RESUME` with the next microframe; `ehci_brcm_reset()` forces big-endian MMIO and writes Broadcom instruction registers.
- Dependencies/integration: extends generic EHCI via `brcm_overrides.reset`, uses platform resources, optional clock, OF compatibles `brcm,ehci-brcm-v2` and `brcm,bcm7445-ehci`, and shared EHCI PM helpers.
- Risks: the workaround temporarily disables local IRQs on the current CPU; reset and resume depend on Broadcom-specific instruction registers being present and endian assumptions being correct.
- Study notes: integration point is mostly the overridden `.reset` and swapped `.hub_control`; otherwise lifecycle is generic `usb_create_hcd()` / `usb_add_hcd()`.
