# Research: sources/bpf-next/drivers/net/ovpn/main.h

Source group: `group-002690-6b5b05f9d2fd`
Grouped report: `Docs/researches/groups/group-002690-6b5b05f9d2fd_research.md`

## `sources/bpf-next/drivers/net/ovpn/main.h`
Minimal public header exposing `ovpn_dev_is_valid()`. Its integration role is as a small type/probing helper for other OVPN components. Study note: nearly all substantive OVPN shared definitions live elsewhere (`ovpnpriv.h`, crypto/bind/io headers), so this file marks the narrow exported surface.
