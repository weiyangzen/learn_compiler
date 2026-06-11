# Research: sources/bpf-next/drivers/dma/qcom/gpi.c

Source group: `group-001269-05daa71c52b1`
Grouped report: `Docs/researches/groups/group-001269-05daa71c52b1_research.md`

## `sources/bpf-next/drivers/dma/qcom/gpi.c`
- Purpose: Qualcomm GPI DMAEngine slave driver for paired TX/RX channels per GPII instance, with explicit hardware ring management for TRE submission and event-ring completion handling.
- Important symbols/configuration: large register/mask block for channel/event context programming; `struct gpi_ring`, `struct gchan`, `struct gpii`, `struct gpi_dev`, `struct gpi_desc`; PM/channel/event state enums; `gpi_cmd_info[]` maps software commands to opcodes and expected resulting states.
- Dependencies: Linux DMAEngine/virt-dma, DT DMA translation, coherent DMA allocation, IRQ/tasklet infrastructure, Qualcomm peripheral config structs from `<linux/dma/qcom-gpi-dma.h>` and protocol IDs from `<dt-bindings/dma/qcom-gpi.h>`.
- Integration role: `gpi_probe()` creates one DMAEngine device spanning multiple GPII instances; `gpi_of_dma_xlate()` binds DT clients by `(chid, seid, protocol)`; `device_config` stores protocol-specific config blobs; `device_prep_slave_sg` emits SPI/I2C TREs; `issue_pending` pushes TREs into per-channel rings; IRQ/tasklet path consumes event ring and completes `virt-dma` descriptors.
- Risks: channel pair coupling is strong (`gpi_ch_init()`, terminate/pause/resume often operate across both channels); event processing depends on PM state/ring pointers staying synchronized; several paths overwrite software state after commands that do not update hardware state (`DEALLOC` cases), so recovery correctness is state-machine sensitive; only single-SG transfers are supported.
- Study notes: SPI and I2C are encoded as 1-3 TRE sequences (`CONFIG0`, `GO`, `DMA/IMMEDIATE_DMA`); event ring ownership is inverted from transfer ring use, with software recycling EV elements after hardware writes them; `ieob_set` alters completion semantics for duplex/fragmented transfers; compatibles carry EE base offset in `.data`.
