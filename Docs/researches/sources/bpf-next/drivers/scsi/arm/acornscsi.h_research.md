# Research: sources/bpf-next/drivers/scsi/arm/acornscsi.h

Source group: `group-003178-5ebd9203f8e5`
Grouped report: `Docs/researches/groups/group-003178-5ebd9203f8e5_research.md`

## `sources/bpf-next/drivers/scsi/arm/acornscsi.h`
Primary hardware/driver header for AcornSCSI. It defines SBIC and DMAC register constants, driver-local enums, debug/status logging helpers, and the `AS_Host` per-adapter state container.

Important symbols/configuration:
- Register maps for WD33C93A (`SBIC_*`, `CMND_*`, `ASR_*`) and DMA controller (`DMAC_*`, `MODECON_*`, `MASK_*`).
- Driver-state enums: `phase_t`, `intr_ret_t`, `dmadir_t`, `syncxfer_t`, `cmdtype_t`, `datadir_t`.
- `ADD_STATUS` macro records per-target/per-host recent phase/SSR history.
- `AS_Host` holds current command pointers, reconnect metadata, queues, per-device sync/disconnect policy, DMA staging state, page-register tracking, and debug/status history.

Dependencies and integration role:
- Pulled into `acornscsi.c`; also includes `queue.h` and `msgqueue.h`, so it is the structural bridge between hardware control and generic queue/message helpers.
- `AS_Host` is allocated as `Scsi_Host` private data via `scsi_host_alloc`.

Risks:
- Bitfields and nested structs encode driver invariants compactly; misuse can desynchronize queue/DMA/phase state.
- `busyluns` is a bitmap sized by expression rather than a named constant, so callers must use the same target/lun encoding convention consistently.

Study notes:
- Keep this open while reading `acornscsi.c`; most “magic” values there come from this header.
- The `phase_t` enum is especially important because the interrupt handler branches almost entirely on it.
