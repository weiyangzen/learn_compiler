# Research: sources/bpf-next/drivers/usb/mtu3/mtu3.h

Source group: `group-003445-66b9937aaa37`
Grouped report: `Docs/researches/groups/group-003445-66b9937aaa37_research.md`

## `sources/bpf-next/drivers/usb/mtu3/mtu3.h`
- Purpose: primary internal header for MTU3 controller, gadget endpoints/requests, OTG switching, and common register helper APIs.
- Important symbols: core state structs `ssusb_mtk`, `mtu3`, `mtu3_ep`, `mtu3_request`, `mtu3_fifo_info`, `mtu3_gpd_ring`, and `otg_switch_mtk`; enums describe speed, ep0 state, and forced dual-role mode; inline helpers wrap register access and container conversions.
- Dependencies/integration: pulls in clock, PHY, regulator, extcon, gadget, OTG, and role-switch APIs, plus local register/QMU headers.
- Risks/study notes: many fields are shared across host/gadget/OTG paths, so lifetime and locking discipline matter; comments around `qmu_gpd` document ABI-like descriptor layout changes for newer hardware (`MTU3_TRUNK_VERS_1003`).
