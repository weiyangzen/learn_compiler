# Research: sources/bpf-next/drivers/scsi/aic7xxx/aic7xxx_core.c

Source group: `group-003174-0d01ed56e186`
Grouped report: `Docs/researches/groups/group-003174-0d01ed56e186_research.md`

## `sources/bpf-next/drivers/scsi/aic7xxx/aic7xxx_core.c`
Purpose: main cross-platform core for the Adaptec `aic7xxx` SCSI HBA driver. It owns sequencer control, SCB lifecycle/queueing, DMA-visible data structures, interrupt handling, transfer negotiation, reset/error recovery, firmware download/patching, and optional target-mode plumbing.

Important symbols/configuration:
- Static lookup tables drive hardware/user-visible behavior: `ahc_chip_names`, `ahc_hard_errors`, `ahc_phase_table`, `ahc_syncrates`.
- `#include "aic7xxx_seq.h"` pulls in sequencer firmware plus patch metadata; `ahc_loadseq()`, `ahc_check_patch()`, and `ahc_download_instr()` adapt/download it per chip features/bugs.
- Core state transitions center on `struct ahc_softc`, `struct scb`, `struct hardware_scb`, `struct ahc_tmode_tstate`, and transfer state in `struct ahc_initiator_tinfo`.
- Feature flags materially change behavior: `AHC_ULTRA2`, `AHC_DT`, `AHC_WIDE`, `AHC_TWIN`, `AHC_QUEUE_REGS`, `AHC_AUTOPAUSE`, `AHC_TARGETMODE`, `AHC_SCB_BTT`, `AHC_PAGESCBS`, `AHC_39BIT_ADDRESSING`.
- Register I/O helpers `ahc_inw/inl/inq` and `ahc_outw/outl/outq` encode the device ABI directly; many routines depend on precise register ordering plus `ahc_flush_device_writes()`/DMA syncs.

Dependencies/integration role:
- Depends on OS/platform shims from `aic7xxx_osm.h` and platform callbacks such as `ahc_platform_alloc/free`, `ahc_platform_scb_free`, `ahc_platform_freeze_devq`, `ahc_platform_abort_scbs`, DMA tag/map helpers, timers, and async notifications.
- Integrates with CAM/SCSI midlayer semantics via transaction status setters, `ahc_done()`, autosense handling, negotiation async events, and target-mode `ccb_*` flows.
- Hardware/firmware integration is tight: host-side queues (`qinfifo`, `qoutfifo`, target command FIFO), on-chip SCB RAM, busy-target table, sequencer critical sections, and message loop must stay coherent.
- Transfer negotiation path is distributed across `ahc_build_transfer_msg()`, `ahc_construct_sdtr/wdtr/ppr()`, `ahc_parse_msg()`, `ahc_set_syncrate()`, `ahc_set_width()`, and `ahc_update_pending_scbs()`.

Risks:
- Many hard-failure paths still `panic()` on queue corruption, SCB mismatches, impossible firmware states, or critical-section loops; this is not defensive against malformed hardware state.
- Concurrency/order sensitivity is high: pause/unpause semantics, queue head swapping in `ahc_swap_with_next_hscb()`, DMA sync windows, and interrupt completion fast path can corrupt state if invariants slip.
- Endianness and address-width handling are subtle: SCB/SG fields are little-endian, SG pointers are offset-biased, and 39-bit addressing needs explicit `HADDR` sequencing.
- Error recovery is broad and invasive: selection timeout, busfree, parity, overrun, and protocol violations can abort large swaths of work and forcibly reset negotiation state to async/narrow.
- `ahc_clear_critical_section()` single-steps sequencer firmware with a hardcoded max step count; correctness depends on firmware critical-section metadata matching the downloaded program.

Study notes:
- Read in layers: initialization/allocation (`ahc_alloc`, `ahc_init_scbdata`, `ahc_chip_init`, `ahc_init`), queueing (`ahc_get_scb`, `ahc_queue_scb`, qinfifo/qoutfifo helpers), interrupts (`ahc_intr`, `ahc_handle_seqint`, `ahc_handle_scsiint`), then negotiation/message code.
- The SCB model is central: host `struct scb` mirrors DMA-visible `hardware_scb`; queueing works by swapping payloads into the reserved “next queued” HSCB to satisfy sequencer expectations.
- Message handling is half firmware, half host-driven. `HOST_MSG_LOOP` hands phase-by-phase byte control to `ahc_handle_message_phase()` and `ahc_parse_msg()`.
- Firmware download logic is ABI-relevant: patch rejection changes instruction addresses, and branch targets are rewritten accordingly.
- Target-mode code is extensive but entirely conditional under `AHC_TARGET_MODE`; if that config is off, many paths collapse to initiator-only behavior.
