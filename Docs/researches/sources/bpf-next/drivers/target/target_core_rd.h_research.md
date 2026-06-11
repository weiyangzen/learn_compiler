# Research: sources/bpf-next/drivers/target/target_core_rd.h

Source group: `group-003358-9e675b381a62`
Grouped report: `Docs/researches/groups/group-003358-9e675b381a62_research.md`

## `sources/bpf-next/drivers/target/target_core_rd.h`
Private header for the ramdisk backend. It defines backend versions, allocation/block-size constants, device flags, and the in-memory layout structs.

Important symbols: `RD_MAX_ALLOCATION_SIZE`, `RD_BLOCKSIZE`, queue-depth constants, flag bits `RDF_HAS_PAGE_COUNT`/`RDF_NULLIO`/`RDF_DUMMY`, `struct rd_dev_sg_table`, `struct rd_dev`, and `struct rd_host`. It also declares `rd_module_init/exit`.

Dependencies are minimal: target-core base types, module/types headers, and cacheline alignment support.

Integration role: `struct rd_dev` embeds `struct se_device` and tracks both normal-data and protection-data SG table arrays; `struct rd_host` supplies per-HBA numbering. Constants here directly shape the allocator behavior in `target_core_rd.c`.

Risks/study notes: `RD_MAX_ALLOCATION_SIZE` implicitly determines SG table fanout and lookup math, so changes there ripple into `rd_get_sg_table`/`rd_get_prot_table`. `RDF_DUMMY` changes reported SCSI device type to `0x3f`, which matters for initiator-visible behavior.
