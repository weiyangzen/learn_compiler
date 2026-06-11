# Research: sources/bpf-next/drivers/net/ethernet/google/Makefile

Source group: `group-002459-505e13fe63e6`
Grouped report: `Docs/researches/groups/group-002459-505e13fe63e6_research.md`

## `sources/bpf-next/drivers/net/ethernet/google/Makefile`
Purpose: vendor-level build wiring for Google Ethernet drivers.

Important symbols/configuration:
- `obj-$(CONFIG_GVE) += gve/`

Dependencies:
- `CONFIG_GVE` from Kconfig.

Integration role:
- Includes the `gve` subdirectory into kernel build when enabled.

Risks:
- None in isolation; this is standard kernel build plumbing.

Study notes:
- Manifest confirms only `gve` is exposed under this vendor subtree here.
