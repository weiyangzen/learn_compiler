# Research: sources/bpf-next/drivers/acpi/mipi-disco-img.c

Source group: `group-001032-fa1be9d0d688`
Grouped report: `Docs/researches/groups/group-001032-fa1be9d0d688_research.md`

## `sources/bpf-next/drivers/acpi/mipi-disco-img.c`
- Purpose: ACPI 6.5 / MIPI DisCo for Imaging support that converts CSI-2 `_CRS` serial bus resources plus `_DSD` properties into software-node graph metadata usable by media drivers.
- Important symbols/config: temporary graph objects `struct crs_csi2` / `struct crs_csi2_connection`; discovery/init/cleanup entrypoints `acpi_mipi_check_crs_csi2`, `acpi_mipi_scan_crs_csi2`, `acpi_mipi_init_crs_csi2_swnodes`, `acpi_mipi_crs_csi2_cleanup`; x86 quirk helper `acpi_graph_ignore_port`.
- Dependencies: ACPI resource walking and attached data, software nodes, generic fwnode property API, V4L2 fwnode bus types, DMI/CPU quirks on x86.
- Integration role: bridges ACPI camera topology into the same graph-style endpoint model used elsewhere in Linux, including lane, clock, polarity, link-frequency, and remote-endpoint data.
- Risks: very allocation- and topology-sensitive. It stages temporary objects across multiple passes, so ordering matters. Remote endpoints may exist before enumerated `acpi_device`s, requiring deferred completion. Property count/overflow guards are present, but missing or malformed firmware data degrades graph completeness.
- Study notes: read it in four passes: `_CRS` extraction -> global temporary graph building -> software-node memory allocation -> final node/property registration once `acpi_device`s exist. The Dell/IPU6 quirk path only applies on specific x86 systems.
