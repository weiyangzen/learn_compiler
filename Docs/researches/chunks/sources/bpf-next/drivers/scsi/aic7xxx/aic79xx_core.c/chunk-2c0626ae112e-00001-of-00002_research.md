## `sources/bpf-next/drivers/scsi/aic7xxx/aic79xx_core.c` (partial chunk)

**Purpose**
- Core, OS-shared logic for the AIC79xx SCSI HBA driver: register/mode control, SCB and scatter-gather setup, interrupt handling, protocol recovery, transfer negotiation, controller reset/init, and sequencer program loading.
- This chunk covers most of the driver’s runtime control plane and ends partway through `ahd_loadseq()`.

**Important symbols and configuration**
- Tables/constants:
  - `ahd_chip_names[]`, `ahd_hard_errors[]`, `ahd_phase_table[]` map chip IDs, hardware error bits, and SCSI phases to human-readable/debug behavior.
  - `num_errors`, `num_phases` are derived from those tables.
  - `#include "aic79xx_seq.h"` pulls in the sequencer program and patch metadata used by `ahd_loadseq()`.
- Mode/register control:
  - `ahd_set_modes`, `ahd_save_modes`, `ahd_restore_modes`, `AHD_ASSERT_MODES` are foundational. Many routines assume correct source/destination hardware mode before touching registers.
  - Low-level register accessors: `ahd_inw/outw`, `ahd_inl/outl`, `ahd_inq/outq`, plus SCB RAM variants.
- SCB/DMA path:
  - `ahd_sg_setup`, `ahd_setup_data_scb`, `ahd_setup_noxfer_scb`, `ahd_queue_scb`, `ahd_sync_scb`, `ahd_sync_sglist`, `ahd_sync_sense`.
  - `ahd_swap_with_next_hscb()` is central to queueing: it swaps the queued HSCB into the location the sequencer already expects.
- Interrupt and recovery path:
  - Top-level ISR: `ahd_intr`.
  - Major handlers: `ahd_handle_seqint`, `ahd_handle_scsiint`, `ahd_handle_hwerrint`, `ahd_handle_transmission_error`, `ahd_handle_lqiphase_error`, `ahd_handle_pkt_busfree`, `ahd_handle_nonpkt_busfree`, `ahd_handle_proto_violation`.
- Negotiation/state:
  - `ahd_fetch_transinfo`, `ahd_set_syncrate`, `ahd_set_width`, `ahd_update_neg_request`, `ahd_update_neg_table`, `ahd_build_transfer_msg`, `ahd_construct_sdtr/wdtr/ppr`.
  - Target-mode support is extensively compiled behind `#ifdef AHD_TARGET_MODE`.
- Init/reset:
  - `ahd_alloc`, `ahd_init`, `ahd_chip_init`, `ahd_reset`, `ahd_reset_channel`, `ahd_default_config`, `ahd_parse_cfgdata`, `ahd_parse_vpddata`.
- Optional/debug feature gates:
  - `AHD_DEBUG`, `AHD_TARGET_MODE`, `AHD_DUMP_SEQ`.
  - Many hardware workaround flags in `ahd->bugs` alter behavior at runtime, e.g. `AHD_INTCOLLISION_BUG`, `AHD_PCIX_SCBRAM_RD_BUG`, `AHD_PACED_NEGTABLE_BUG`.

**Dependencies visible in this chunk**
- Headers:
  - `aic79xx_osm.h`: OS/platform abstractions, DMA, timers, CAM/SCSI glue, allocation helpers.
  - `aic79xx_inline.h`: register/macro helpers.
  - `aicasm/aicasm_insformat.h`: sequencer instruction formatting.
  - `aic79xx_seq.h`: generated sequencer program, patch table, critical sections.
- External/platform hooks used heavily:
  - DMA/tag APIs (`ahd_dma_tag_create`, `ahd_dmamem_alloc`, `ahd_dmamap_sync`, etc.).
  - Platform lifecycle and queue hooks (`ahd_platform_alloc/free/init`, `ahd_platform_abort_scbs`, `ahd_platform_freeze_devq`, `ahd_platform_set_tags`).
  - CAM/SCSI helpers (`ahd_send_async`, `xpt_*`, `spi_populate_*_msg`).
- Data structures assumed from headers:
  - `struct ahd_softc`, `struct scb`, `struct hardware_scb`, `struct ahd_tmode_tstate`, `struct ahd_initiator_tinfo`, `struct ahd_completion`.

**Integration role**
- This is the main shared hardware engine beneath any OS-specific wrapper: platform code allocates/maps memory and exposes bus accessors, while this file owns adapter state transitions and protocol correctness.
- It bridges three layers:
  - host OS request/completion objects (`scb`, CAM/platform callbacks),
  - DMA-visible descriptors and queues (`hardware_scb`, SG lists, qin/qout),
  - chip/sequencer register programming and firmware patch download.
- Sequencer interaction is especially tight: host code must mirror firmware assumptions about FIFO state, SCB layout, negotiation tables, and interrupt semantics.

**Risks and sharp edges**
- Heavy reliance on exact register ordering and mode correctness; many helpers are unsafe unless caller already selected the right hardware mode.
- Busy-wait polling is common (`ahd_pause`, reset/flush paths, FIFO waits). Misbehaving hardware can stall CPU or force panic paths.
- Error handling is intentionally aggressive: many impossible states call `panic()`, which is acceptable for kernel-driver integrity but high impact.
- DMA coherency is manual. Missing a sync before/after queue ownership transfers can corrupt command state.
- Hardware workaround branches are pervasive; behavior depends on subtle `features`/`bugs` flags and on bus mode (LVD/SE, packetized vs non-packetized, 32/64-bit addressing).
- Queue manipulation is intricate:
  - host-side `qinfifo` bookkeeping,
  - on-chip waiting lists / busy TCL table,
  - `MK_MESSAGE` special handling,
  - SCB collision lists for tag aliasing.
- Message/negotiation handling mixes protocol parsing with live hardware control; regressions here can cause repeated bus resets or silent fallback to async/narrow transfers.

**Study notes**
- Read this file in clusters rather than top-to-bottom:
  1. Mode/register primitives and SCB/DMA setup.
  2. `ahd_intr` plus `ahd_handle_seqint` / `ahd_handle_scsiint`.
  3. Negotiation path: `ahd_build_transfer_msg` -> `ahd_parse_msg` -> `ahd_set_width/syncrate`.
  4. Reset/init path: `ahd_reset` -> `ahd_chip_init` -> `ahd_init`.
- Track three state domains while reading:
  - software state in `ahd_softc`,
  - DMA-visible SCB/SG memory,
  - chip register/sequencer state.
- Pay special attention to functions that intentionally emulate sequencer behavior in host code, especially `ahd_run_data_fifo()` and `ahd_flush_qoutfifo()`.
- This chunk ends mid-`ahd_loadseq()`, so sequencer patch/critical-section download logic is only partially visible here.
