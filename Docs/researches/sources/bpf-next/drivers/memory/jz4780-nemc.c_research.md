# Research: sources/bpf-next/drivers/memory/jz4780-nemc.c

Source group: `group-002274-c2a4194b8879`
Grouped report: `Docs/researches/groups/group-002274-c2a4194b8879_research.md`

## `sources/bpf-next/drivers/memory/jz4780-nemc.c`
- Purpose: Ingenic JZ47xx/JZ4780 external memory/NAND controller parent driver; configures per-bank timings from DT and instantiates child devices.
- Important symbols/config: exported helpers `jz4780_nemc_num_banks()`, `jz4780_nemc_set_type()`, `jz4780_nemc_assert()`; timing conversion helpers; `jz4780_nemc_configure_bank()` parses `ingenic,nemc-*` DT properties.
- Dependencies/integration: platform driver with SoC-specific limits via `struct jz_soc_info`; child devices are created only after bank conflict checks and timing setup.
- Risks/study notes: probe force-clears `NEMC_NFCSR`, which may discard bootloader state; the driver intentionally maps only the first `0x54` bytes so EFUSE can coexist; unsupported bus widths currently hard-fail even though earlier SoCs may support more modes.
