# Research: sources/bpf-next/drivers/scsi/BusLogic.c

Source group: `group-003167-6bb837a88d77`
Grouped report: `Docs/researches/groups/group-003167-6bb837a88d77_research.md`

## `sources/bpf-next/drivers/scsi/BusLogic.c`

- Purpose: full BusLogic MultiMaster and FlashPoint SCSI host adapter driver implementation, covering PCI/ISA/EISA probing, firmware command transport, adapter configuration discovery, DMA CCB/mailbox management, command submission/completion, error recovery, `/proc` reporting, and module option parsing.
- Important symbols/configuration:
  - Driver globals: `blogic_drvr_options`, `blogic_probe_options`, `blogic_global_options`, `blogic_probeinfo_list`, and `blogic_host_list` coordinate multi-adapter discovery and runtime configuration.
  - `blogic_cmd()` is the low-level firmware command engine for MultiMaster adapters, handling opcode/parameter/reply exchange, timeouts, interrupt interactions, and command-invalid recovery.
  - Probe pipeline:
    - `blogic_init_mm_probeinfo()` and `blogic_init_fp_probeinfo()` enumerate PCI devices and build ordered probe candidates.
    - `blogic_probe()`, `blogic_hwreset()`, `blogic_checkadapter()`, `blogic_rdconfig()`, `blogic_reportconfig()`, `blogic_getres()`, `blogic_create_initccbs()`, `blogic_initadapter()`, `blogic_inquiry()` perform staged validation and setup.
  - DMA/runtime structures:
    - CCB allocation groups via `blogic_init_ccbs()`, `blogic_create_addlccbs()`, `blogic_alloc_ccb()`, `blogic_dealloc_ccb()`.
    - MultiMaster mailbox ring setup in `blogic_initadapter()` and command dispatch through `blogic_write_outbox()`.
    - FlashPoint path is delegated to `FlashPoint.c` / SCCB manager callbacks.
  - Command path:
    - `blogic_qcmd_lck()` builds CCBs, maps SG/sense DMA, tracks per-target stats and tag activation, then hands work to mailboxes or FlashPoint firmware.
    - `blogic_inthandler()`, `blogic_scan_inbox()`, and `blogic_process_ccbs()` translate completions into SCSI results and `scsi_done()`.
  - Reset and policy:
    - `blogic_hostreset()` and `blogic_resetadapter()` implement adapter reset/reinit.
    - `blogic_sdev_configure()` applies per-target queue depth and may grow CCB allocation.
    - `blogic_diskparam()` exposes BIOS geometry behavior, including partition-table overrides.
    - `blogic_parseopts()` parses module/kernel options for probe order, queue depths, tag queue policy, settle time, and tracing.
- Dependencies:
  - Linux SCSI midlayer, PCI, DMA mapping, legacy port I/O, `/proc`, MSDOS partition helpers, and the bundled `FlashPoint.c`.
  - Structure and opcode definitions come from `BusLogic.h`.
- Integration role: this is a self-contained legacy HBA driver bridging BusLogic firmware protocols to the Linux SCSI core. It supports two backend implementations: native MultiMaster mailbox firmware and FlashPoint SCCB-manager calls, selected at probe time.
- Risks:
  - Includes `FlashPoint.c` directly, so compilation/integration is unusually tight.
  - Many operations assume 32-bit DMA addresses (`dma_set_mask(...32)`, casts to `u32` for CCB/mailbox fields); this is deliberate but constraining.
  - `blogic_inbox_to_ccb()` linearly scans all CCBs to resolve DMA handles; simple but potentially costly and brittle if list corruption occurs.
  - Some legacy assumptions are called out in comments: shared-IRQ deadlock avoidance, timeout-driven recovery, old firmware quirks, and large option parser surface.
  - The abort handler is compiled out with `#if 0`, leaving host reset as the visible EH path in this subset.
- Study notes:
  - Read in pipeline order: probe/config (`blogic_init*`, `blogic_rdconfig`) -> runtime resources (`blogic_initadapter`, CCBs) -> I/O path (`blogic_qcmd_lck`, `blogic_inthandler`, `blogic_process_ccbs`).
  - Distinguish MultiMaster mailbox semantics from FlashPoint callback-driven semantics; the file interleaves both.
  - `/proc` stats and logging functions are helpful for understanding the driver’s intended operational model and failure taxonomy.
