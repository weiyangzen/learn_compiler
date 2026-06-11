# Research: sources/bpf-next/drivers/net/fddi/Kconfig

Source group: `group-002676-93dd8e7e51fc`
Grouped report: `Docs/researches/groups/group-002676-93dd8e7e51fc_research.md`

## `sources/bpf-next/drivers/net/fddi/Kconfig`
- Purpose/integration: top-level FDDI driver menu and per-adapter options for DEC and SysKonnect hardware.
- Important symbols/config: `FDDI` tristate gates the subtree; `DEFZA`, `DEFXX`, and `SKFP` expose TurboChannel/EISA/PCI variants, with `SKFP` additionally selecting `BITREVERSE`.
- Study notes/risks: this subset only shows configuration plumbing; the help text documents supported hardware breadth and points to `Documentation/networking/device_drivers/fddi/skfp.rst` for the SysKonnect driver.
