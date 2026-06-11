# Research: sources/bpf-next/drivers/scsi/scsi_transport_spi.c

Source group: `group-003276-31eac1d2c612`
Grouped report: `Docs/researches/groups/group-003276-31eac1d2c612_research.md`

## `sources/bpf-next/drivers/scsi/scsi_transport_spi.c`
- Purpose: Parallel SCSI (SPI) transport class providing host/target sysfs attributes, transport negotiation helpers, device blacklist handling, and domain validation (DV) logic for SPI buses.
- Important symbols/configuration: `struct spi_internal` wraps the transport template plus `struct spi_function_template *f`. Static knobs include `SPI_MAX_ECHO_BUFFER_SIZE`, `DV_LOOPS`, `DV_TIMEOUT`, `DV_RETRIES`, and a small blacklist (`spi_static_device_list`) that disables IU on specific tape devices.
- Sysfs/configuration surface: host attributes expose `signalling`, `host_width`, and `hba_id`; target attributes expose negotiated and maximum SPI parameters such as `period`, `offset`, `width`, `iu`, `dt`, `qas`, and protocol extras (`wr_flow`, `rd_strm`, `rti`, `pcomp_en`, `hold_mcs`). Visibility and writeability are derived at runtime from target capabilities plus callback presence in `spi_function_template`.
- Device initialization: `spi_device_configure()` copies device inquiry-derived capabilities into target transport attributes, applying blacklist overrides. `spi_setup_transport_attrs()` seeds default transport values and synchronization state for each target.
- Domain validation path: `spi_dv_device()` is the main validator. It quiesces the device/target, runs inquiry consistency checks, optionally widens the bus, negotiates sync/DT/IU/QAS, and then retrains on failure via `spi_dv_retrain()`, progressively disabling IU, then QAS, then reducing transfer period, finally falling back to async. If an echo buffer exists (`spi_dv_device_get_echo_buffer()`), it performs stronger write/read pattern tests with `spi_dv_device_echo_buffer()`.
- Scheduling/integration: DV can run immediately (`spi_dv_device`) or later via workqueue (`spi_schedule_dv_device`). Helpers like `spi_display_xfer_agreement()` format current transfer settings for logs, and `spi_populate_*_msg()` / `spi_print_msg()` support SPI message construction and debugging.
- Dependencies: built on SCSI core transport infrastructure, block layer command execution via `scsi_execute_cmd()`, power-management helpers, device info blacklist APIs, and HBA-specific callbacks in `spi_function_template`.
- Risks: DV is stateful and invasive; it quiesces I/O, manipulates negotiated bus settings, and depends on device honesty about echo-buffer support. The retraining ladder is robust but complex, and the sysfs store paths use permissive string-to-int parsing (`simple_strtoul`) with limited validation.
- Study notes: read this file as two subsystems sharing one transport template: sysfs transport negotiation controls and the DV engine. The DV fallback sequence is the most behaviorally important logic.
