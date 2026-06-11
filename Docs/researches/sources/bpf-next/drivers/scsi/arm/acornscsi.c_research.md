# Research: sources/bpf-next/drivers/scsi/arm/acornscsi.c

Source group: `group-003178-5ebd9203f8e5`
Grouped report: `Docs/researches/groups/group-003178-5ebd9203f8e5_research.md`

## `sources/bpf-next/drivers/scsi/arm/acornscsi.c`
Full Acorn SCSI card driver built around a WD33C93A SBIC plus on-board DMA controller. It implements a detailed software phase machine for selection, message exchange, disconnect/reconnect, DMA-backed data transfer, abort, and host reset.

Important symbols/configuration:
- Debug macros (`DEBUG_*`, `DEBUG`, `NO_WRITE`) materially affect diagnostics and can block writes to chosen targets.
- Synchronous transfer defaults: `SDTR_SIZE`, `SDTR_PERIOD`, `DEFAULT_PERIOD`, plus runtime globals `sdtr_period` and `sdtr_size`.
- Key state-machine functions: `acornscsi_kick`, `acornscsi_sbicintr`, `acornscsi_message`, `acornscsi_sendcommand`, `acornscsi_sendmessage`, `acornscsi_done`.
- DMA paths: `acornscsi_dma_setup`, `acornscsi_dma_intr`, `acornscsi_dma_cleanup`, `acornscsi_dma_adjust`, guarded by `USE_DMAC`.
- Queueing/EH entry points: `acornscsi_queuecmd`, `acornscsi_abort`, `acornscsi_host_reset`.
- Probe/remove path uses Acorn expansion-card APIs (`ecard_request_resources`, `ecardm_iomap`, `ecard_register_driver`).

Dependencies and integration role:
- Depends on `acornscsi.h` for hardware register definitions and `AS_Host`, `msgqueue.h`/`queue.h` for command/message queues, and `arm_scsi.h` for `scsi_pointer` helpers.
- Integrates as a `Scsi_Host` with a custom `scsi_host_template`; this is a classic midlayer-facing low-level driver rather than libsas/libata style.
- Uses both MMIO register programming and custom page-windowed memory access for DMA buffer staging.

Risks:
- The driver is phase-machine heavy and uses raw SSR status codes (`0x1f`, `0x8e`, etc.); maintaining correctness requires preserving these transitions exactly.
- Many paths assume interrupt-disabled or carefully serialized contexts; `acornscsi_kick` explicitly warns that some updates must be atomic w.r.t. IRQ handling.
- `USE_DMAC` is effectively mandatory per comment; PIO-only support is not maintained.
- Error handling is pragmatic rather than minimal: unexpected phases often fall back to ABORT, and reset drains disconnected queues without explicit command completion shown here.
- Some legacy constructs are intentionally tolerated, e.g. `BELT_AND_BRACES` buffer-length fixup in `arm_scsi.h` and extensive printk-based debugging.

Study notes:
- Read in layers: hardware access/reset helpers first, then DMA helpers, then message/command functions, then `acornscsi_sbicintr`, which is the real control-flow hub.
- The reconnect/disconnect logic is central to understanding why commands live in `issue`, `disconnected`, `SCpnt`, and `origSCpnt`.
- The `/proc`/`show_info` path is useful because it exposes what the driver itself considers important state: queue stats, recent phases, sync/tagging status.
