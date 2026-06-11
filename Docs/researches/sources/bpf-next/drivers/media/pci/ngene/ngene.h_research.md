# Research: sources/bpf-next/drivers/media/pci/ngene/ngene.h

Source group: `group-002170-5a782bb34b80`
Grouped report: `Docs/researches/groups/group-002170-5a782bb34b80_research.md`

## `sources/bpf-next/drivers/media/pci/ngene/ngene.h`
- Purpose: shared ABI/header for the nGene driver family, defining MMIO addresses, firmware command formats, DMA/ring-buffer layouts, stream flags, device/channel structures, and exported cross-file prototypes.
- Important symbols/config: command opcodes (`enum OPCODES`), shared-memory offsets (`HOST_TO_NGENE`, `NGENE_EVENT`, etc.), packed firmware structs, buffer sizes/ring constants, `struct ngene`, `struct ngene_channel`, `struct ngene_info`, and IO mode/type enums.
- Dependencies/integration: included by all nGene source files and directly includes `cxd2099.h`, DVB/media headers, I2C, DMA, and workqueue types.
- Risks/study notes: many structures are hardware/firmware ABI and marked packed; field names like `Mode` vs `mode` and `State` vs `HWState` are easy to confuse; this header is the best starting point for understanding channel/buffer ownership across the subsystem.
