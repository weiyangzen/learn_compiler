# Research: sources/bpf-next/drivers/block/floppy.c

Source group: `group-001065-9827a72a878e`
Grouped report: `Docs/researches/groups/group-001065-9827a72a878e_research.md`

## `sources/bpf-next/drivers/block/floppy.c`

Purpose: legacy floppy block driver implementing controller discovery, media autodetection, request execution, formatting, ioctls, compat ioctls, power-management resume, and module/boot-time initialization. It owns the full hardware state machine for FDC access, DMA setup, motor control, seek/recalibrate/reset handling, and blk-mq request completion.

Important symbols/configuration:
- Core globals: `fdc_state[]`, `drive_state[]`, `drive_params[]`, `current_type[]`, `floppy_type[]`, `default_drive_params[]`, `floppy_sizes[]`.
- Synchronization/state: `floppy_mutex`, `open_lock`, `floppy_lock`, `fdc_busy`, `command_status`, `usage_count`, waitqueues `fdc_wait` / `command_done`, ordered workqueue `floppy_wq`.
- Request path: `floppy_queue_rq()`, `process_fd_request()`, `redo_fd_request()`, `make_raw_rw_request()`, `rw_interrupt()`, `request_done()`.
- Hardware path: `set_dor()`, `set_fdc()`, `lock_fdc()/unlock_fdc()`, `reset_fdc()`, `recalibrate_floppy()`, `seek_floppy()`, `setup_DMA()`, `output_byte()`, `result()`, `floppy_interrupt()`.
- Formatting/raw commands: `do_format()`, `setup_format_params()`, `floppy_raw_cmd_ioctl()` behind `CONFIG_BLK_DEV_FD_RAWCMD`.
- UAPI/control: `fd_ioctl()`, `fd_locked_ioctl()`, compat handlers under `CONFIG_COMPAT`.
- Boot/module config: `floppy_setup()` parses boot/module options via `config_params[]`; module params expose `floppy`, `FLOPPY_IRQ`, `FLOPPY_DMA`.

Dependencies:
- Heavy dependence on Linux block layer (`blk_mq`, `gendisk`, request helpers), timers/workqueues, `uaccess`, and arch hooks from `asm/floppy.h`, `asm/dma.h`, `asm/irq.h`.
- Hardware register protocol comes via `linux/fd.h`, `linux/fdreg.h`, CMOS constants, DMA helpers, and platform driver/device registration.
- Optional behavior is gated by `CONFIG_BLK_DEV_FD_RAWCMD`, `CONFIG_COMPAT`, and arch-specific `fd_*` hooks/macros.

Integration role:
- Registers block major `FLOPPY_MAJOR`, creates one base disk per drive and lazily allocates typed aliases in `floppy_probe()`.
- Exposes block ops `floppy_fops` (`open`, `release`, `ioctl`, `getgeo`, `check_events`, compat ioctl).
- Cooperates with platform PM via `floppy_resume()` and exposes per-drive sysfs `cmos` attribute through platform devices.

Risks:
- Extremely stateful global design: many operations communicate via shared globals (`raw_cmd`, `cont`, `current_drive`, `current_fdc`, `do_floppy`), so concurrency and reentrancy bugs are easy.
- Mixed interrupt/workqueue/timer control flow is fragile; lost interrupts or timeout ordering errors trigger reset/retry paths.
- Buffer/DMA logic is defensive but complex; partial-sector handling, virtual DMA fallback, and track buffering are high-risk for data corruption regressions.
- User-controlled geometry/ioctl paths mutate runtime format tables and media state; validation exists but compatibility paths widen the surface.
- Several comments explicitly note historical hardware quirks and imperfect recovery.

Study notes:
- Read in layers: initialization/resource acquisition, FDC command state machine, request assembly/track buffer logic, then ioctl/format/raw-command paths.
- The `cont_t` continuation table is the key abstraction for asynchronous control flow.
- Track the meaning of `FD_RAW_*` flags and `drive_state.flags`; much of the behavior branches on them.
- `disk_change()`, `seek_floppy()`, and `floppy_ready()` form the core media-presence / readiness pipeline.
