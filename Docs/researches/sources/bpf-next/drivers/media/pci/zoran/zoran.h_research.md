# Research: sources/bpf-next/drivers/media/pci/zoran/zoran.h

Source group: `group-002177-e2e5f35a6eac`
Grouped report: `Docs/researches/groups/group-002177-e2e5f35a6eac_research.md`

## `sources/bpf-next/drivers/media/pci/zoran/zoran.h`
- Purpose: master shared header for the Zoran PCI MJPEG driver family.
- Important symbols/config: `struct zoran` aggregates V4L2 device/queue, I2C adapter, subdevs, attached codec/VFE handles, board metadata, timing/norm/input state, DMA ring bookkeeping (`stat_com`, `stat_comb`, `inuse[]`), and debug counters; `struct card_info` describes per-board routing, GPIO/GPCS wiring, norms, inputs, subdevices, and init hook.
- Dependencies/integration: includes vb2/V4L2/I2C/PCI and `zr36057.h`; exports `btread/btwrite` macros for MMIO access and `zrdev_*` logging wrappers used throughout the driver and codec helpers.
- Risks: the header exposes a large mutable shared state surface; many fields are coupled to invisible sequencing rules in `zoran_device.c` and `zoran_driver.c`.
- Study notes: `map_mode`, `codec_mode`, `queued_bufs`, and the `jpg_*` indices are the key state fields for streaming behavior.
