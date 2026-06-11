# Research: sources/bpf-next/arch/arm/mach-mv78xx0/mpp.c

Source group: `group-000699-f1966e7fbbeb`
Grouped report: `Docs/researches/groups/group-000699-f1966e7fbbeb_research.md`

## `sources/bpf-next/arch/arm/mach-mv78xx0/mpp.c`
- Thin wrapper around Orion MPP configuration. It detects the silicon variant from PCIe device/revision IDs and passes the variant mask plus pin list to `orion_mpp_conf()`.
- Risks/study notes: unsupported variants log an error and return a zero mask, so MPP setup becomes effectively best-effort.
