# Research: sources/bpf-next/drivers/scsi/isci/sas.h

Source group: `group-003215-9da22c39090b`
Grouped report: `Docs/researches/groups/group-003215-9da22c39090b_research.md`

## `sources/bpf-next/drivers/scsi/isci/sas.h`
- Purpose: local protocol definitions for SATA FIS types, SSP IU wire layouts, selected SMP request payload layouts, and a simple SAS address wrapper.
- Important symbols: FIS constants like `FIS_REGH2D`, `FIS_PIO_SETUP`, `FIS_DATA`; `SSP_RESP_IU_MAX_SIZE`; packed `struct ssp_cmd_iu`, `struct ssp_task_iu`, `struct smp_req`, and specific SMP request bodies.
- Dependencies: only includes `<linux/kernel.h>` here, but the structures are consumed widely by `request.c` and related code paths.
- Integration role: acts as the driver-local wire-format header for building SSP/STP/SMP command and response buffers placed into SCU task contexts or copied from unsolicited frames.
- Risks: comments explicitly note several items belong in `<scsi/sas.h>` instead; duplication with kernel-wide protocol definitions can drift. `struct sci_sas_address` is a custom split-`u32` representation while much of libsas uses byte arrays.
- Study notes: these structures are packed protocol payloads, not higher-level driver state. Endianness handling is mostly done in callers with `sci_swab32_cpy()` and explicit field writes.
