# Research: sources/bpf-next/drivers/scsi/elx/efct/efct_scsi.h

Source group: `group-003196-b74fead65498`
Grouped report: `Docs/researches/groups/group-003196-b74fead65498_research.md`

## `sources/bpf-next/drivers/scsi/elx/efct/efct_scsi.h`
Purpose: public SCSI/FCP-facing API and constants for the EFCT target/initiator transport layer.

Important symbols/configuration:
- Command flags: `EFCT_SCSI_CMD_*` for direction/task attribute and first-burst error state.
- Data/response flags: `EFCT_SCSI_LAST_DATAPHASE`, `EFCT_SCSI_NO_AUTO_RESPONSE`, `EFCT_SCSI_LOW_LATENCY`, WQ steering/class masks.
- `struct efct_scsi_cmd_resp` models synthesized FCP response metadata including residuals and sense.
- `enum efct_scsi_io_status` is the normalized completion vocabulary used by upper layers.
- TMF enums: `efct_scsi_tmf_cmd`, `efct_scsi_tmf_resp`.
- `struct efct_scsi_sgl` is the software scatterlist entry format passed into hardware-SGL builders.
- Declares all exported target functions from `efct_scsi.c` and FC transport/vport helpers from `efct_xport.c`.

Dependencies:
- Includes SCSI host and FC transport headers; this is the public interface crossing into storage core and transport code.

Integration role:
- Serves as the protocol-level contract between unsolicited-frame logic, LIO target integration, xport registration, and the low-level hardware dispatch layer.

Risks:
- `EFCT_SCSI_WQ_CLASS(x)` looks suspicious: it masks before shifting instead of masking raw class value then shifting into place.
- API surface mixes target, transport, and vport helpers, reflecting broad cross-subsystem coupling.

Study notes:
- The flag namespace is important when reading `efct_unsol.c`, `efct_lio.c`, and `efct_scsi.c`.
- `enum efct_scsi_io_status` is the key translation layer from WCQE-local errors to storage-core-visible semantics.
