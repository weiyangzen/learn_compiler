# Research: sources/bpf-next/drivers/scsi/sym53c8xx_2/sym_glue.c

Source group: `group-003282-a908f7cdf414`
Grouped report: `Docs/researches/groups/group-003282-a908f7cdf414_research.md`

## `sources/bpf-next/drivers/scsi/sym53c8xx_2/sym_glue.c`

- Purpose: Linux-facing adapter layer. It exposes the core driver to the PCI and SCSI midlayers, handles module parameters, probe/remove, queueing, interrupt/timer entry points, error recovery hooks, transport attributes, and host registration.
- Important symbols/configuration:
  - Global setup: `sym_driver_setup`, `sym_debug_flags`, `sym2_setup_params()`.
  - Module params map directly into `sym_driver_setup` fields (`cmd_per_lun`, `burst`, `led`, `diff`, `irqm`, `buschk`, `hostid`, `verb`, `debug`, `settle`, `nvram`, `excl`, `safe`).
  - `struct sym_ucmd` stores per-command EH completion state in `scsi_cmd_priv()`.
  - Queue/data path: `sym_queue_command()`, `sym_setup_cdb()`, `sym_setup_data_and_start()`, `sym_scatter()`, `sym_xpt_done()`, `sym_set_cam_result_error()` in the companion glue header/core.
  - Error handling: `sym53c8xx_eh_abort_handler`, `sym53c8xx_eh_target_reset_handler`, `sym53c8xx_eh_bus_reset_handler`, `sym53c8xx_eh_host_reset_handler`.
  - Device lifecycle: `sym_attach()`, `sym_detach()`, `sym2_probe()`, `sym2_remove()`, PCI AER callbacks, and transport setters (`sym2_set_offset/period/width/dt`).
- Dependencies/integration:
  - Depends on Linux SCSI, SPI transport, PCI, timer, and interrupt APIs.
  - Bridges to core logic in `sym_hipd.c` through calls like `sym_hcb_attach`, `sym_queue_scsiio`, `sym_interrupt`, `sym_reset_scsi_bus`, `sym_start_up`, `sym_abort_scsiio`, and `sym_dump_registers`.
  - Uses chip/firmware metadata from `sym_find_firmware()`, `sym_lookup_chip_table()`, and NVRAM helpers.
- Risks:
  - `sym53c8xx_eh_target_reset_handler()` logs success/failure via `sts` but always returns `SCSI_SUCCESS`; that looks like a behavioral mismatch for the EH contract.
  - `sym2_setup_params()` parses `excl_string` by repeated `simple_strtoul()` without delimiter validation; malformed strings may partially consume input silently.
  - `sym_setup_data_and_start()` hard-fails `DMA_BIDIRECTIONAL`; callers must never rely on fallback handling.
  - `sym_scatter()` adjusts odd transfer lengths for wide transfers by padding and tracking `odd_byte_adjustment`; correctness depends on core residual/error logic.
  - Probe failure path intentionally returns `-ENODEV` for all failures, which simplifies probing but hides specific causes from callers.
- Study notes:
  - This file is best read as the OS shim around `sym_hipd.c`; almost all policy/hardware sequencing is delegated there.
  - The attach path is: PCI enable/resources -> chip check/workarounds/MMIO -> firmware/core attach -> IRQ -> bus reset/startup -> `scsi_add_host()`/scan.
  - The EH handlers coordinate with core completion by planting a `completion` pointer into per-command private storage and waiting for `sym_xpt_done()`.
