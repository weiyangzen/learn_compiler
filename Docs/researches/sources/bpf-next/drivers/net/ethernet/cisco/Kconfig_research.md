# Research: sources/bpf-next/drivers/net/ethernet/cisco/Kconfig

Source group: `group-002441-33bb8b2ca13a`
Grouped report: `Docs/researches/groups/group-002441-33bb8b2ca13a_research.md`

## `sources/bpf-next/drivers/net/ethernet/cisco/Kconfig`
- Purpose: top-level Cisco Ethernet vendor menu.
- Important symbols/config: `NET_VENDOR_CISCO` is a bool gated by `PCI`, defaults to `y`, and conditionally includes `drivers/net/ethernet/cisco/enic/Kconfig`.
- Integration role: purely build-time plumbing; selecting `N` hides Cisco subdriver questions without directly changing kernel behavior otherwise.
- Risks/study notes: no runtime logic; dependency on `PCI` means Cisco Ethernet support is entirely skipped on non-PCI builds.
