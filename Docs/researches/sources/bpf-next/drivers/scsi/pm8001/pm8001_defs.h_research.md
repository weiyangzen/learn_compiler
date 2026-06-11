# Research: sources/bpf-next/drivers/scsi/pm8001/pm8001_defs.h

Source group: `group-003250-3111ca8bafd4`
Grouped report: `Docs/researches/groups/group-003250-3111ca8bafd4_research.md`

## `sources/bpf-next/drivers/scsi/pm8001/pm8001_defs.h`
- **Purpose:** Central driver-wide enums and build-time limits for PM8001-family adapters: chip flavors, PHY/link enums, queue/memory sizing, and a few state flags.
- **Important symbols/config:** `enum chip_flavors`; `enum phy_speed`; `enum data_direction`; `enum port_type`; queue/device caps such as `PM8001_MAX_CCB`, `PM8001_MPI_QUEUE`, `PM8001_MAX_DEVICES`; memory regions `AAP1`, `IOP`, `NVMD`, `FW_FLASH`, `FORENSIC_MEM`; `PM8001_EVENT_LOG_SIZE`; `enum mpi_err`; `PHY_*` state macros.
- **Dependencies:** Consumed broadly by the driver, especially `pm8001_hwi.c`, for table sizes, queue depth calculations, link-rate translation, memory-region indexing, and DMA/SG limits.
- **Integration role:** This file fixes the structural assumptions the rest of the driver builds around: maximum CCB table size, maximum inbound/outbound queue counts, DMA page sizing, and region numbering inside `pm8001_ha->memoryMap`.
- **Risks:** These are compile-time ceilings baked into loops, array indexing, and resource allocation. Any mismatch with newer silicon/firmware capabilities would be systemic. `PORT_TYPE_*` uses shifted `long` constants while most surrounding code stores them in smaller integer fields.
- **Study notes:** Keep this open while reading `pm8001_hwi.c`; many loops and modulo operations silently rely on these caps rather than querying hardware dynamically.
