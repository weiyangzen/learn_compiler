# Research: sources/bpf-next/drivers/scsi/aic7xxx/aic79xx_core.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/scsi/aic7xxx/aic79xx_core.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/scsi/aic7xxx/aic79xx_core.c/chunk-2c0626ae112e-00001-of-00002_research.md` |
| 2 | 262144-296684 | `Docs/researches/chunks/sources/bpf-next/drivers/scsi/aic7xxx/aic79xx_core.c/chunk-2c0626ae112e-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-2c0626ae112e-00001-of-00002`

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

### Chunk 2: `chunk-2c0626ae112e-00002-of-00002`

## `sources/bpf-next/drivers/scsi/aic7xxx/aic79xx_core.c`

Partial chunk covers sequencer firmware patch/download handling, diagnostic state dumping, SEEPROM/flexport access, and target-mode helpers guarded by `AHD_TARGET_MODE`.

Purpose:
This code supports low-level Adaptec AIC79xx controller operation. It rewrites sequencer firmware addresses after conditional patch removal, downloads instructions into sequencer RAM with parity/endian handling, probes sequencer stack depth, prints controller register state for diagnostics, reads/writes SEEPROM/VPD data, arbitrates flexport board-control access, and optionally processes target-mode incoming commands.

Important symbols:
- `ahd_check_patch()` walks the compiled `patches[]` table and decides whether firmware instructions should be accepted or skipped based on `patch_func(ahd)`.
- `ahd_resolve_seqaddr()` maps original sequencer addresses to downloaded addresses after skipped patches.
- `ahd_download_instr()` loads one firmware instruction from `seqprog`, adjusts branch targets, substitutes downloaded constants when parity bit is used as a marker, computes odd parity, endian-converts, then writes to `SEQRAM`.
- `ahd_probe_stack_size()` writes/readbacks nonzero patterns through `STACK` to infer stack depth.
- `ahd_print_register()` formats bitfield register values using an `ahd_reg_parse_entry_t` table.
- `ahd_dump_card_state()` pauses hardware if needed, saves modes, emits a large register/SCB/FIFO/stack dump, restores stack contents and mode state, then unpauses if it paused the card.
- `ahd_read_seeprom()`, `ahd_write_seeprom()`, `ahd_wait_seeprom()` operate the controller SEEPROM state machine via `SEEADR`, `SEECTL`, `SEEDAT`, `SEESTAT`.
- `ahd_verify_vpd_cksum()` and `ahd_verify_cksum()` validate VPD and SEEPROM checksums.
- `ahd_write_flexport()`, `ahd_read_flexport()`, `ahd_wait_flexport()` access flexport board-control registers through `BRDCTL`/`BRDDAT`.
- Under `AHD_TARGET_MODE`, `ahd_find_tmode_devs()`, `ahd_run_tqinfifo()`, and `ahd_handle_target_cmd()` map incoming target-mode commands to CAM ATIOs.

Dependencies:
- Hardware register I/O helpers: `ahd_inb/outb`, `ahd_inw/outw`, `ahd_inl`, SCBRAM variants, `ahd_flush_device_writes()`.
- Sequencer firmware globals/types: `seqprog`, `patches`, `struct patch`, `union ins_formats`, opcode constants.
- Kernel services: `printk`, `panic`, `kmemdup`, `kfree`, `memcpy`, `offsetof`, `ARRAY_SIZE`, `min`.
- CAM/SCSI concepts and constants in target-mode code: `union ccb`, `cam_status`, `CAM_*`, `MSG_IDENTIFY_*`, `CMD_GROUP_CODE_SHIFT`, `xpt_done()`.
- Queue/list macros: `LIST_FOREACH`, `TAILQ_FOREACH`, `SLIST_*`.

Integration role:
This chunk sits close to the hardware/firmware boundary. Sequencer download logic adapts a compiled firmware image to the detected controller features and bugs. Diagnostic dumping bridges hardware register state, software SCB queues, and sequencer-visible queues. SEEPROM/flexport routines provide persistent adapter configuration and board-control plumbing. Target-mode code integrates hardware incoming-command FIFOs with CAM target-mode request delivery.

Risks:
- `ahd_download_instr()` casts `&seqprog[instrptr * 4]` to `uint32_t *`; alignment assumptions matter on strict-alignment architectures unless `seqprog` is suitably aligned.
- Patch/address resolution depends on sorted `patches[]` entries and correct `skip_instr`/`skip_patch` metadata; bad tables can corrupt branch targets.
- Several failures call `panic()`, appropriate for impossible firmware/hardware states but high blast radius.
- `ahd_probe_stack_size()` loops until mismatch; it relies on finite hardware stack behavior.
- `ahd_dump_card_state()` touches many registers and FIFO/stack state; it carefully saves/restores modes and stack, but diagnostic paths can still perturb fragile hardware if assumptions break.
- `ahd_read_seeprom()` bytestream mode advances `buf` as `uint16_t *` after writing two bytes, which is intentional but easy to misread.
- Target-mode command handling assumes `lstate` or `black_hole` is available before dereferencing; disabled-LUN paths depend on target-mode setup invariants not visible in this chunk.

Study notes:
- Read the sequencer patch table and opcode format definitions alongside `ahd_check_patch()`, `ahd_resolve_seqaddr()`, and `ahd_download_instr()`; those three form the firmware relocation pipeline.
- For diagnostics, trace mode transitions in `ahd_dump_card_state()` before interpreting register reads.
- For persistent configuration, compare `struct seeprom_config` and `struct vpd_config` layouts with checksum ranges here.
- Target-mode code has substantial disabled blocks under `#if NOT_YET`; distinguish compiled behavior from historical/planned implementation.
