# Research: sources/bpf-next/drivers/scsi/sym53c8xx_2/sym_glue.h

Source group: `group-003282-a908f7cdf414`
Grouped report: `Docs/researches/groups/group-003282-a908f7cdf414_research.md`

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
