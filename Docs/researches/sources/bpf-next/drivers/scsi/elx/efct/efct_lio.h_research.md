# Research: sources/bpf-next/drivers/scsi/elx/efct/efct_lio.h

Source group: `group-003196-b74fead65498`
Grouped report: `Docs/researches/groups/group-003196-b74fead65498_research.md`

## `sources/bpf-next/drivers/scsi/elx/efct/efct_lio.h`
Purpose: LIO-target-specific type definitions, state bits, debug macros, and top-level init/exit prototypes.

Important symbols/configuration:
- Debug/state macros: `efct_lio_io_printf`, `efct_lio_tmfio_printf`, `efct_set_lio_io_state`.
- `struct efct_scsi_tgt`: target-device-global state, high-watermark accounting, nport/tpg pointers, vport list, and WWNN.
- `struct efct_node`: target-side per-initiator/session wrapper with `se_session`, FC identifiers, active IO list, and refcount.
- `struct efct_scsi_tgt_io`: target-private per-command extension containing `se_cmd`, sense buffer, DMA direction, TMF metadata, segment mapping progress, error state, and response flags.
- Configfs/fabric objects: `efct_lio_vport`, `efct_lio_nport`, `efct_lio_tpg`, `efct_lio_nacl`, `efct_lio_vport_list_t`.
- Bitmask state values `EFCT_LIO_STATE_*` trace command progression through LIO and SCSI completion stages.

Dependencies:
- Includes `efct_scsi.h` and target-core headers; embedded types link LIO, generic IO, and FC transport layers.

Integration role:
- Provides the glue data model shared by `efct_lio.c`, `efct_scsi.c`, and unsolicited command handling.

Risks:
- State is tracked as ORed bits, not a linear enum, so ordering/invariant bugs are easy to hide.
- `struct efct_node` lifetime is sensitive because it is referenced from xarray lookup, session callbacks, and active IOs.

Study notes:
- `efct_scsi_tgt_io` is effectively the LIO shadow of `struct efct_io`; examine both together.
- The watermark fields in `struct efct_scsi_tgt` explain later task-set-full behavior.
