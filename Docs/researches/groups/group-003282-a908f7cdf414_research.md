## `sources/bpf-next/drivers/scsi/sym53c8xx_2/sym_fw2.h`

- Purpose: defines the controller “firmware” image as C data for the Symbios/LSI SCRIPTS engine. `SYM_FWA_SCR`, `SYM_FWB_SCR`, and `SYM_FWZ_SCR` model labeled script regions; the three static initializers are the actual instruction streams and data slots downloaded to chip RAM or run from host memory.
- Important symbols/configuration:
  - Struct field sizes are the label map. Comments explicitly warn that changing script contents requires updating array lengths.
  - Heavy compile-time shaping via `SYM_CONF_TARGET_ROLE_SUPPORT`, `SYM_CONF_IARB_SUPPORT`, `SYM_CONF_DMA_ADDRESSING_MODE`, `SYM_CONF_MAX_TASK`, and `SYM_CONF_MAX_SG`.
  - `DATA_IN`/`DATA_OUT` bodies are placeholders filled at runtime; many jumps use `PADDR_A/B(...)` and `offsetof(...)` into driver-owned C structs like `sym_ccb`, `sym_dsb`, `sym_tcb`, `sym_lcb`, `sym_hcb`.
  - `SCRIPTA` covers hot-path execution: queue fetch, selection, phase dispatch, data moves, completion, disconnect/reselect, and phase-mismatch mini-scripts (`pm0_*`, `pm1_*`).
  - `SCRIPTB` holds slower/error/negotiation paths: abort selection, extended message parsing, negotiation replies, data overrun handling, reselect aborts, bad status, phase-mismatch save logic, WSR residue handling, and script data slots (`zero`, `scratch`, `done_pos`, `startpos`, `targtbl`).
  - `SCRIPTZ` is a tiny snoop/cache-coherency test program.
- Dependencies/integration:
  - Consumed by firmware setup/patch/bind code in the host driver; `sym_hipd.c` references many labels by address (`SCRIPTA_BA`, `SCRIPTB_BA`, `SCRIPTZ_BA`) and depends on exact layout.
  - Tightly coupled to chip registers and SCSI message/status constants via macros such as `SCR_MOVE_TBL`, `SCR_INT`, `SCR_WAIT_RESEL`, `M_*`, `SIR_*`, `HF_*`, `HS_*`.
- Risks:
  - Extremely brittle ABI between script image and C structs: any struct layout drift or wrong `offsetof()` target breaks hardware execution.
  - Conditional compilation changes array sizes and label addresses; mixing config variants with wrong patch/bind logic would be catastrophic.
  - Comments identify critical regions (`GETJOB_BEGIN..END`, `DONE..DONE_END`, abort/reselect paths) where interruption may force full reset.
  - Several chip-specific errata workarounds are embedded inline (`C1010-33`, `C1010-66`, WSR handling); changes need hardware-context awareness.
- Study notes:
  - Read this as microcode, not ordinary C data. The section comments are the control-flow guide.
  - Track the scheduler loop first: `start -> select -> dispatch -> {data/msg/status} -> complete/done`.
  - The `pm_*` and `wsr_*` blocks are central for phase mismatch and odd-byte residue behavior.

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

## `sources/bpf-next/drivers/scsi/sym53c8xx_2/sym_glue.h`

- Purpose: Linux-specific glue declarations and compatibility macros used by the portable core.
- Important symbols/configuration:
  - Linux config knobs: `SYM_CONF_TIMER_INTERVAL`, `SYM_OPT_LIMIT_COMMAND_REORDERING`, and explicit `#undef SYM_OPT_HANDLE_DEVICE_QUEUEING`.
  - Logging wrappers (`printf_*`), memory barrier macros, endian conversion helpers for script words (`cpu_to_scr`, `scr_to_cpu`).
  - Linux-owned per-object extensions:
    - `struct sym_slcb`: per-LUN queueing state seen by the OS (`reqtags`, `scdev_depth`).
    - `struct sym_shcb`: per-host Linux fields (`Scsi_Host *`, MMIO mappings, timer, settle timing, instance naming).
    - `struct sym_device`: probe-time PCI/MMIO/chip/NVRAM bundle.
    - `struct sym_data`: `Scsi_Host` private area carrying `sym_hcb *`, PCI device, and PCI-error-recovery completion.
  - Result helpers: `sym_set_cam_status()`, `sym_get_cam_status()`, `sym_set_cam_result_ok()`.
- Dependencies/integration:
  - Pulls in Linux PCI/SCSI headers plus driver-private headers `sym53c8xx.h`, `sym_defs.h`, `sym_misc.h`, `sym_fw.h`, `sym_hipd.h`.
  - Exposes the interface between the OS wrapper (`sym_glue.c`) and core (`sym_hipd.c`): command completion, result building, queue setup, bus error logging, register dump.
- Risks:
  - Big-endian handling is explicitly incomplete: chip big-endian addressing mode is rejected with `#error`.
  - The barrier commentary is important: memory barriers alone are not always enough because PCI posted writes may still require dummy reads for ordering.
  - `struct sym_device` includes nested `s` fields solely because I/O macros expect a member named `s`; that coupling is non-obvious.
- Study notes:
  - This header is the key to understanding which pieces are Linux policy versus portable driver core.
  - The `sym_shcb` fields are embedded into `sym_hcb` via other headers; many timer/reset/logging paths in `sym_glue.c` and `sym_hipd.c` rely on them.

## `sources/bpf-next/drivers/scsi/sym53c8xx_2/sym_hipd.c`

- Purpose: main host-independent driver core. It owns chip discovery metadata, register programming, firmware/script integration, queue management, interrupt handling, negotiation, task recovery, residual computation, and DMA/CCB/LCB lifecycle.
- Important symbols/configuration:
  - Core startup/reset/attach: `sym_chip_reset`, `sym_soft_reset`, `sym_reset_scsi_bus`, `sym_prepare_setting`, `sym_start_up`, `sym_hcb_attach`, `sym_hcb_free`.
  - Interrupt/error path: `sym_interrupt`, `sym_int_ma`, `sym_int_par`, `sym_int_sir`, `sym_int_sto`, `sym_int_udc`, `sym_int_sbmc`, `sym_log_hard_error`, `sym_dump_registers`.
  - Queueing/completion: `sym_put_start_queue`, `sym_wakeup_done`, `sym_queue_scsiio`, `sym_complete_ok`, `sym_complete_error`, `sym_flush_busy_queue`, `sym_flush_comp_queue`.
  - Resource management: `sym_get_ccb`, `sym_free_ccb`, `sym_alloc_ccb`, `sym_alloc_lcb`, `sym_alloc_lcb_tags`, `sym_free_lcb`, `sym_ccb_from_dsa`.
  - Negotiation/state: `sym_prepare_nego`, `sym_sync_nego*`, `sym_wide_nego*`, `sym_ppr_nego*`, `sym_settrans`, `sym_setsync`, `sym_setwide`, `sym_setpprot`, `sym_check_goals`.
  - Recovery helpers: `sym_sir_bad_scsi_status`, `sym_sir_task_recovery`, `sym_clear_tasks`, `sym_abort_scsiio`, `sym_reset_scsi_target`.
  - Data-pointer/residual logic: `sym_int_ma`, `sym_modify_dp`, `sym_evaluate_dp`, `sym_compute_residual`.
  - Hardware description: `sym_dev_table`, `sym_lookup_chip_table`; optional `sym_lookup_dmap`/`sym_update_dmap_regs` under 64-bit segmented DMA mode.
- Dependencies/integration:
  - Consumes Linux glue services (`sym_xpt_done`, `sym_xpt_async_bus_reset`, `sym_log_bus_error`) and firmware images/labels from `sym_fw*.h`.
  - Heavily depends on driver-private structs/macros from included headers: register accessors (`OUTB`, `INL`, etc.), feature flags (`FE_*`), host/ccb/tcb/lcb layouts, SCSI message/status constants, queue primitives.
  - Script labels are a hard ABI: many restart/error paths jump directly to `SCRIPTA_BA/SCRIPTB_BA(...)`.
- Risks:
  - Very high hardware-coupled complexity. Correctness depends on precise synchronization between DMA-visible data structures, script addresses, and host-side recovery logic.
  - Residual and MODIFY DATA POINTER handling are intentionally intricate; comments admit the residual model is difficult and only approximate under some error paths.
  - Interrupt recovery logic depends on identifying whether DSP lies inside “critical paths”; mistakes here can lose queue state and force resets.
  - Numerous chip- and revision-specific workarounds exist (clocking, parity, FIFO, C1010/896/875 quirks, PCI cache/parity behavior). Changes require per-chip awareness.
  - Allocation/free paths span normal memory and DMA memory with hashed DSA lookup tables; partial failures in attach rely on outer cleanup.
- Study notes:
  - Read in layers:
    1. `sym_dev_table`/`sym_prepare_setting()` for hardware capability model.
    2. `sym_hcb_attach()` + `sym_start_up()` for memory layout, script loading, and register programming.
    3. `sym_queue_scsiio()`/`sym_put_start_queue()` for the submission path.
    4. `sym_interrupt()` + `sym_int_sir()` for steady-state execution.
    5. Negotiation and phase-mismatch helpers last; they are the most detail-dense.
  - The central design idea is split responsibility: SCRIPTS handles the fast path on the chip, while C code handles policy, recovery, and patching/restart decisions.
