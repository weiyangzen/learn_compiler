# Research: sources/bpf-next/drivers/net/ethernet/microsoft/Kconfig

Source group: `group-002597-328aa1e361e3`
Grouped report: `Docs/researches/groups/group-002597-328aa1e361e3_research.md`

## `sources/bpf-next/drivers/net/ethernet/microsoft/Kconfig`

- Purpose: Kconfig entrypoint for Microsoft Ethernet drivers, currently the Azure MANA driver.
- Important symbols/configuration: `NET_VENDOR_MICROSOFT` vendor menu bool; `MICROSOFT_MANA` tristate with dependencies on `PCI_MSI`, `PCI_HYPERV`, and architecture gating `X86_64 || (ARM64 && !CPU_BIG_ENDIAN)`. It selects `AUXILIARY_BUS`, `PAGE_POOL`, and `NET_SHAPER`.
- Dependencies: standard kernel Kconfig symbols for PCI/MSI/Hyper-V and selected subsystems.
- Integration role: controls whether the Microsoft subtree and `mana/` objects build at all.
- Risks: help text says “only supported on X86_64” while dependency also permits little-endian ARM64, so documentation and actual build gating are not perfectly aligned in this snapshot.
- Study notes: the vendor bool is only a menu gate; the real driver toggle is `CONFIG_MICROSOFT_MANA`.
