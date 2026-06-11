# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/conn.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/conn.h`
Strongly typed connector enumeration and connector-table parser. The long `enum dcb_connector_type` documents many physical connector encodings, including HDMI/DP/LVDS/TV/dock forms; parse APIs return `nvbios_connE` with type, HPD, DP, and LCD info. Integration role is display topology interpretation from VBIOS. Risk is semantic drift with vendor docs; the comment already flags one HDMI naming discrepancy.
