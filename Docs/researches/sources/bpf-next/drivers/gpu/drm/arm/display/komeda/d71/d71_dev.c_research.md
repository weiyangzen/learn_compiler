# Research: sources/bpf-next/drivers/gpu/drm/arm/display/komeda/d71/d71_dev.c

Source group: `group-001610-91f23392ea2e`
Grouped report: `Docs/researches/groups/group-001610-91f23392ea2e_research.md`

## `sources/bpf-next/drivers/gpu/drm/arm/display/komeda/d71/d71_dev.c`
- Purpose: D71 chip-level driver logic for identification, IRQ handling, resource enumeration, opmode control, reset, and IOMMU/TBU connect-disconnect.
- Important symbols/configuration: `d71_irq_handler`, `d71_enable_irq`, `d71_change_opmode`, `d71_flush`, `d71_reset`, `d71_enum_resources`, `d71_init_fmt_tbl`, `d71_connect_iommu`, `d71_identify`; large `d71_format_caps_table`.
- Dependencies/integration: ties generic `komeda_dev_funcs` to D71 hardware; uses `d71_component.c` for block probing and `d71_regs.h` for all MMIO definitions.
- Risks/study notes: IRQ decoding and status clearing are per-block and easy to get wrong; opmode/TBU transitions rely on polling and exact status bits. The format table is also critical because it defines user-visible format/modifier/rotation capability.
