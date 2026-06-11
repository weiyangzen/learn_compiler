# Research: sources/bpf-next/drivers/media/pci/zoran/zoran_card.c

Source group: `group-002177-e2e5f35a6eac`
Grouped report: `Docs/researches/groups/group-002177-e2e5f35a6eac_research.md`

## `sources/bpf-next/drivers/media/pci/zoran/zoran_card.c`
- Purpose: board detection/parameter handling layer for ZR36057/36067 cards; owns PCI probe/remove, board tables, I2C bus setup, videocodec attachment, debugfs, and default parameter validation.
- Important symbols/config: module params `card[]`, `default_input`, `default_mux`, `default_norm`, `video_nr[]`, `pass_through`; huge `zoran_cards[]` table maps board IDs to decoders/encoders, norms, GPIO wiring, codec types, and init callbacks; `zoran_check_jpg_settings()` validates/clamps compressed-capture geometry/decimation; `zoran_probe()` sequences DMA mask, PCI enable, IRQ, I2C, videocodec bus, codec attach, and hardware init.
- Dependencies/integration: bridges PCI IDs to `struct card_info`; uses `videocodec_init/attach`, `zoran_i2c_init`, `zoran_init_hardware`, and video queue/device setup from other files.
- Risks: runtime behavior is heavily board-table-driven; codec attachment first matches by flags, then rejects wrong `type`; probe error paths are long and partially asymmetric; AVS6EYES is explicitly not autodetectable.
- Study notes: this file explains the driver’s historical hardware matrix better than any other source in the subset; read it before the low-level device file.
