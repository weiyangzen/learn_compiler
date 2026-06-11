# Research: sources/bpf-next/drivers/net/ethernet/socionext/Kconfig

Source group: `group-002651-d283b964690e`
Grouped report: `Docs/researches/groups/group-002651-d283b964690e_research.md`

## `sources/bpf-next/drivers/net/ethernet/socionext/Kconfig`
- Purpose: Kconfig menu for Socionext Ethernet drivers.
- Important symbols/configuration: `NET_VENDOR_SOCIONEXT` is the vendor menu gate; `SNI_AVE` enables the UniPhier AVE driver and selects `MFD_SYSCON` and `PHYLIB`; `SNI_NETSEC` enables the Synquacer NETSEC driver and selects `PHYLIB`, `PAGE_POOL`, and `MII`.
- Dependencies: each driver has SoC/firmware gating via `ARCH_UNIPHIER` or `ARCH_SYNQUACER`, `COMPILE_TEST`, `OF`, and `HAS_IOMEM`.
- Integration role: this is the build-time switchboard that exposes `netsec.c` and any sibling Socionext drivers to kernel configuration.
- Risks: `SNI_NETSEC` hard-selects `PAGE_POOL`, which is essential because the implementation uses page-pool-backed RX buffers and XDP. `OF` is mandatory even though the driver later contains ACPI paths, so actual build exposure is narrower than the code’s runtime probing logic suggests.
- Study notes: the mismatch between `SNI_NETSEC`’s `depends on ... && OF` and the source file’s ACPI support is worth remembering.
