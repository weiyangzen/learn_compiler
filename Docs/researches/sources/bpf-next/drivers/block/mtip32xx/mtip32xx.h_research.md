# Research: sources/bpf-next/drivers/block/mtip32xx/mtip32xx.h

Source group: `group-001066-bb99fcfbb4a4`
Grouped report: `Docs/researches/groups/group-001066-bb99fcfbb4a4_research.md`

## `sources/bpf-next/drivers/block/mtip32xx/mtip32xx.h`
- Purpose: hardware/software contract for the Micron SSD driver: device IDs, limits, timeouts, flag bits, tag math, ATA FIS layout, AHCI command header/PRD layout, and the core in-memory driver structs.
- Important symbols/configuration: `MTIP_MAX_SLOT_GROUPS`, `MTIP_MAX_COMMAND_SLOTS`, `MTIP_MAX_SG`, `MTIP_TAG_INTERNAL`, timeout constants, rebuild constants, and `MTIP_DDF_STOP_IO`/`MTIP_PF_PAUSE_IO` define most runtime policy. `DEFINE_HANDLER(group)` generates per-slot-group ISR workqueue callbacks.
- Dependencies: ATA types, blk status/request infrastructure, IRQ/work structs, config controlled by `DEBUG` and `CONFIG_COMPAT` in the C file.
- Integration role: all major runtime structs (`smart_attr`, `host_to_dev_fis`, `mtip_cmd_hdr`, `mtip_cmd_sg`, `mtip_cmd`, `mtip_port`, `driver_data`) are shared by probe, I/O submit, interrupt, reset, and ioctl code in `mtip32xx.c`.
- ABI/binary-tooling relevance: `host_to_dev_fis`, `mtip_cmd_hdr`, and `mtip_cmd_sg` must match device DMA layout exactly; comments document bit-level requirements such as 128-byte command table alignment and 8-byte data alignment constraints.
- Risks: many state bits are packed into plain `unsigned long` fields and depend on disciplined atomic bitops; `struct mtip_cmd` overlays scatterlist storage with internal-command metadata through a union, so call-path separation matters.
- Study notes: understand this file before the `.c` file; most of the driver’s complexity comes from how these layout definitions map blk-mq requests into controller-visible FIS/header/PRD memory.
