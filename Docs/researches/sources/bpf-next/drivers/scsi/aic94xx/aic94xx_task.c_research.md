# Research: sources/bpf-next/drivers/scsi/aic94xx/aic94xx_task.c

Source group: `group-003177-cf7d963c06e8`
Grouped report: `Docs/researches/groups/group-003177-cf7d963c06e8_research.md`

## `sources/bpf-next/drivers/scsi/aic94xx/aic94xx_task.c`
- Purpose: builds executable SCBs for SAS tasks (ATA/STP, SMP, SSP), handles DMA mapping/unmapping, and completes tasks from done-list status.
- Important symbols: `asd_map_scatterlist()`, `asd_unmap_scatterlist()`, protocol-specific builders/unbuilders (`asd_build_ata_ascb`, `asd_build_smp_ascb`, `asd_build_ssp_ascb`), completion path `asd_task_tasklet_complete()`, and queue accounting via `asd_can_queue()` / `asd_can_dequeue()`.
- Dependencies: SAS core task model (`struct sas_task`, task status enums, protocol helpers), DMA API, SG iteration macros, `asd_ascb` allocation/posting helpers, and driver SCB layout definitions from included headers.
- Integration role: main outbound I/O submission layer from libsas into aic94xx sequencer commands, plus inbound translation from hardware done-list opcodes back into libsas task status.
- Risks: SMP path does not check `dma_map_sg()` failures; STP assumes libata pre-mapped SGs; the multi-SG handling uses a split inline/external SG list format that is easy to misread; completion opcode mapping is dense and fallback behavior for unknown codes is mostly logging.
- Study notes: follow `asd_execute_task()` end-to-end. The data path is protocol builder -> `asd_post_ascb_list()` -> tasklet completion -> protocol unbuilder. `data_dir_flags[]` is the shared mapping between Linux DMA direction and on-wire SCB flags.
