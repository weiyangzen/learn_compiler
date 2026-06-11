# Research: sources/bpf-next/drivers/net/usb/cdc_mbim.c

Source group: `group-002707-ff9f4d2ab892`
Grouped report: `Docs/researches/groups/group-002707-ff9f4d2ab892_research.md`

## `sources/bpf-next/drivers/net/usb/cdc_mbim.c`

Purpose: MBIM-over-usbnet driver layered on `cdc_ncm`, adding MBIM session/VLAN mapping, WDM control subdriver registration, and MBIM-specific RX/TX transformations.

Important symbols/configuration: `struct cdc_mbim_state` stores `cdc_ncm_ctx`, PM reference count, subdriver, and flags like `FLAG_IPS0_VLAN`; `cdc_mbim_bind()` optionally switches the control altsetting, then calls `cdc_ncm_bind_common()` and registers a `cdc-wdm` subdriver for MBIM control messaging; `cdc_mbim_tx_fixup()` maps VLAN tags to MBIM IPS/DSS session signatures; `cdc_mbim_rx_fixup()` walks NCM NDP tables and reconstructs Ethernet-like skbs with synthetic headers and VLAN tags; `MBIM_IPS0_VID` reserves VLAN 4094 for tagged IP session 0.

Dependencies: `cdc_ncm`, `cdc-wdm`, IPv4/IPv6 helpers, VLAN acceleration, neighbor discovery for manual NA replies when `IFF_NOARP` is set, USB autosuspend coordination.

Integration role: supplies several `driver_info` variants for quirks such as default ZLP sending, NDP-at-end, and altsetting-toggle avoidance; integrates control plane and data plane under one usbnet-facing netdev.

Risks: session mapping drops unsupported VLAN ranges by design; PM handling merges usbnet and subdriver requests via a counter and ignores `rv` on return path; RX parser trusts NCM verification helpers and adds MBIM-specific signature interpretation; the `IFF_NOARP` workaround for IPv6 ND is subtle and easy to regress.

Study notes: understand this as “NCM payload engine plus MBIM multiplexing policy”; read `cdc_mbim_tx_fixup()` and `cdc_mbim_process_dgram()` together to see the session-to-VLAN ABI.
