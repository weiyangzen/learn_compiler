# Research: sources/bpf-next/drivers/gpu/drm/bridge/cadence/Makefile

Source group: `group-001614-27c4170704da`
Grouped report: `Docs/researches/groups/group-001614-27c4170704da_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/cadence/Makefile`
- Purpose: object composition for the Cadence bridge drivers.
- Important symbols/configuration: `cdns-dsi.o` from `cdns-dsi-core.o` plus optional `cdns-dsi-j721e.o`; `cdns-mhdp8546.o` from `cdns-mhdp8546-core.o`, `cdns-mhdp8546-hdcp.o`, plus optional `cdns-mhdp8546-j721e.o`.
- Dependencies: directly mirrors the Kconfig symbols defined in the sibling `Kconfig`.
- Integration role: determines final module/built-in object makeup and shows that HDCP support is always part of `cdns-mhdp8546` when that driver is enabled.
- Risks: no logic beyond Kbuild composition; the main thing to watch is that wrapper objects are conditionally appended, not separate modules.
- Study notes: useful as a quick map of source-file grouping before reading the Cadence implementation files.
