# Research: sources/bpf-next/include/linux/mfd/lpc_ich.h

Source group: `group-003776-cc84102df85f`
Grouped report: `Docs/researches/groups/group-003776-cc84102df85f_research.md`

## `sources/bpf-next/include/linux/mfd/lpc_ich.h`
- Purpose: shared metadata for Intel LPC/ICH MFD support, mainly GPIO/TCO/SPI capability description.
- Important symbols: resource indices `ICH_RES_GPIO`/`ICH_RES_GPE0`, `enum lpc_gpio_versions`, and `struct lpc_ich_info` carrying device name, iTCO version, GPIO flavor, Intel SPI type, optional GPIO descriptor table, and `use_gpio`.
- Dependencies: `linux/platform_data/x86/spi-intel.h` for `enum intel_spi_type`; forward declarations for `struct lpc_ich_gpio_info` and `struct software_node`.
- Integration role: likely used by PCI/LPC probe tables to describe per-chip wiring and decide which subdevices/features to instantiate.
- Risks/study notes: `name[32]` is fixed-size, so table initializers must fit; `use_gpio` is `u8` but semantically boolean-like; this header is descriptive only, so behavior depends on consuming tables and probe code not shown.
