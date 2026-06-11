# Research: sources/bpf-next/drivers/gpu/drm/ast/ast_drv.c

Source group: `group-001612-df435c8e9adc`
Grouped report: `Docs/researches/groups/group-001612-df435c8e9adc_research.md`

## `sources/bpf-next/drivers/gpu/drm/ast/ast_drv.c`
- Purpose: top-level PCI DRM driver for AST: device enabling, MMIO/VGA access enablement, chip/config-mode detection, generation dispatch, registration, and PM hooks.
- Important symbols: `ast_device_init()`, `__ast_device_set_tx_chip()`, `ast_detect_chip()`, `ast_pci_probe()`, suspend/resume helpers, and `ast_driver`.
- Dependencies/integration: bridges PCI resources to the generation-specific constructors and later PM paths call back into `ast_post_gpu()` and mode-config resume helpers.
- Risks: chip/config detection mixes DT, P2A availability, VGA-only state, and revision decoding; mistakes here would send hardware down the wrong generation path. `ast_enable_mmio()` installs a devm cleanup that re-enables standard VGA decode, so lifetime assumptions around ioregs matter.
- Study notes: only PCI IDs `0x2000` and `0x2010` are matched, but later revision decoding fans out into newer AST generations.
