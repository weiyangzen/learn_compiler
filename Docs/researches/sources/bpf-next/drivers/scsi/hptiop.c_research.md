# Research: sources/bpf-next/drivers/scsi/hptiop.c

Source group: `group-003207-09104e54825d`
Grouped report: `Docs/researches/groups/group-003207-09104e54825d_research.md`

## `sources/bpf-next/drivers/scsi/hptiop.c`
Purpose: main implementation of the HighPoint RocketRAID 3xxx/4xxx SCSI PCI driver. It handles adapter-family-specific transport setup, PCI probe/remove, interrupt handling, synchronous firmware messaging, SCSI command submission/completion, DMA request allocation, and controller reset/shutdown.

Important symbols/configuration:
- Three hardware families are supported through `struct hptiop_adapter_ops`: Intel/ITL, Marvell/MV, and MVFREY. Family-specific functions implement wait-ready, BAR mapping, interrupt ack/mask, config exchange, request posting, and optional comm reset.
- Synchronous firmware control path: `iop_send_sync_msg()`, `iop_send_sync_request_*()`, `iop_get_config_*()`, `iop_set_config_*()`, `hptiop_initialize_iop()`.
- Data path: `hptiop_queuecommand_lck()` allocates a request, validates target/LUN, builds SG via `hptiop_buildsgl()`, populates `hpt_iop_request_scsi_command`, and dispatches through `ops->post_req`.
- Completion path: `hptiop_finish_scsi_req()` maps firmware result codes to SCSI midlayer results, handles residuals and sense data, unmaps DMA, calls `scsi_done()`, and returns the request to the free list.
- Probe path configures DMA mask, MMIO BARs, firmware readiness, config negotiation, interrupt registration, request-buffer allocation, host template fields, and scanning.

Dependencies:
- Kernel PCI/SCSI/DMA/IRQ APIs and `hptiop.h` for hardware register layouts, request formats, and adapter ops.
- Uses `scsi_dma_map`, `scsi_dma_unmap`, `scsi_for_each_sg`, `scsi_add_host`, `scsi_scan_host`, `wait_event_timeout`, coherent DMA allocation, and raw `readl/writel`.

Integration role:
- This is the driver’s operational core; `hptiop.h` is the contract, and this file instantiates it.
- `hptiop_id_table` maps PCI IDs directly to the appropriate ops table, making family dispatch fully data-driven at probe time.
- Sysfs exposure is limited but present via `driver-version` and `firmware-version` host attributes.

Risks:
- Request free-list handling (`get_req`/`free_req`) assumes serialization by the SCSI host lock; misuse outside that context would corrupt the list.
- Several synchronous waits poll with `msleep(1)` and call interrupt handlers manually; timeout/error behavior is simple and may leave ambiguous controller state.
- `hptiop_finish_scsi_req()` copies sense data from `req->sg_list` on check condition; this is implementation-specific and worth verifying against the request layout contract in `hptiop.h`.
- Probe/remove error paths are nontrivial; cleanup correctness depends on matching family-specific alloc/map stages.
- MVFREY queue pointer/toggle handling is subtle and firmware-protocol-specific.

Study notes:
- The file is best read in layers: family transport primitives first, then common sync messaging, then queuecommand/completion, then probe/remove lifecycle.
- The common design pattern is “normalize family-specific mechanics behind `ops`, keep SCSI-facing logic shared.”
