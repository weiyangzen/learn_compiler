# Research: sources/bpf-next/drivers/scsi/esas2r/esas2r.h

Source group: `group-003199-572e5438fa83`
Grouped report: `Docs/researches/groups/group-003199-572e5438fa83_research.md`

## `sources/bpf-next/drivers/scsi/esas2r/esas2r.h`
- Purpose: main internal driver header. It binds Linux SCSI/PCI infrastructure to the VDA ABI, defines hardware register constants, driver-global tunables, core runtime structs, and many inline helpers for request lifecycle, SG setup, interrupts, and adapter state.
- Important symbols/configuration: module-tunable globals like `sgl_page_size`, `num_requests`, `num_sg_lists`, `interrupt_mode`; hardware register/doorbell constants; `struct esas2r_adapter`, `esas2r_request`, `esas2r_target`, `esas2r_disc_context`, `esas2r_flash_context`, `esas2r_sg_context`, `esas2r_sas_nvram`; state bits `AF_*`/`AF2_*`; inline helpers such as `esas2r_rq_init_request`, `esas2r_sgc_init`, `esas2r_build_sg_list`, `esas2r_disable_chip_interrupts`, and `esas2r_schedule_tasklet`.
- Dependencies/integration: includes kernel SCSI and PCI headers plus local `esas2r_log.h`, `atioctl.h`, and `atvda.h`. All implementation files depend on this header for shared state layout and function declarations.
- Integration role: this is the contract between firmware-facing code and OS-facing code. `esas2r_adapter` aggregates DMA memory, queue state, interrupt state, flash/NVRAM state, discovery state, event queues, and host integration. Inline request initialization writes directly into VDA request memory and populates `req_table` for completion lookup.
- Risks: correctness depends heavily on shared mutable bitfields and list membership invariants. Handle uniqueness is split between a low-word table index and a wrapping high-word refcount. Endianness assumptions are pervasive; several fields are treated as plain host integers in some paths. The header also hardcodes firmware/API-version behavior boundaries (`AF_LEGACY_SGE_MODE`, `max_vdareq_size`, `build_sgl`).
- Study notes: read this alongside `atvda.h` first, then treat each `.c` file as implementing one subsystem over these structs: discovery (`disc_ctx`), flash (`flash_context`), interrupts/recovery (`flags`, queues), and I/O (`sg_context`, `targetdb`).
