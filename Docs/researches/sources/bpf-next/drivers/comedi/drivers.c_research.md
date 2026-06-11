# Research: sources/bpf-next/drivers/comedi/drivers.c

Source group: `group-001200-ce7a3177c5a4`
Grouped report: `Docs/researches/groups/group-001200-ce7a3177c5a4_research.md`

## `sources/bpf-next/drivers/comedi/drivers.c`
- Purpose: central COMEDI driver/core support file for device attachment, auto-configuration, driver registration, subdevice allocation, async bookkeeping, generic helpers, and detach cleanup.
- Key symbols:
  - Registration/attach: `comedi_driver_register()`, `comedi_driver_unregister()`, `comedi_device_attach()`, `comedi_auto_config()`, `comedi_auto_unconfig()`.
  - Resource helpers: `comedi_set_hw_dev()`, `comedi_alloc_devpriv()`, `comedi_alloc_subdevices()`, `comedi_alloc_subdev_readback()`, `comedi_load_firmware()`, `comedi_check_request_region()`, `comedi_legacy_detach()`.
  - Async/data-path helpers: `comedi_timeout()`, `comedi_dio_insn_config()`, `comedi_dio_update_state()`, `comedi_bytes_per_scan*()`, `comedi_nscans_left()`, `comedi_nsamples_left()`, `comedi_inc_scan_progress()`, `comedi_handle_events()`, `comedi_readback_insn_read()`.
- Dependencies: broad COMEDI internal API (`comedi_internal.h`, buffer/minor allocation, event handling), kernel resource APIs, firmware loader, lockdep, and driver-provided `attach`/`auto_attach`/`detach` hooks.
- Integration role: this is the hub every low-level COMEDI driver relies on. `comedi_device_postconfig()` normalizes subdevices after driver setup, adds default handlers, initializes async buffers, and marks the device attached.
- Risks:
  - Several helpers assume caller locking (`dev->mutex`, `attach_lock`) and running-state reference helpers are obeyed.
  - `comedi_device_postconfig()` rejects malformed async subdevices late, so attach bugs surface after much setup.
  - Manual attach path (`comedi_device_attach`) depends on board-name matching via `comedi_recognize()` and driver-maintained metadata layout (`board_name`, `offset`, `num_names`).
