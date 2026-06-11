# Research: sources/bpf-next/drivers/usb/typec/ucsi/cros_ec_ucsi.c

Source group: `group-003465-ffb0b8871b85`
Grouped report: `Docs/researches/groups/group-003465-ffb0b8871b85_research.md`

## `sources/bpf-next/drivers/usb/typec/ucsi/cros_ec_ucsi.c`
- **Purpose:** ChromeOS EC-backed UCSI transport driver using EC host commands plus USB-PD notifier events.
- **Important symbols:** `struct cros_ucsi_data`, `cros_ucsi_read()`, `cros_ucsi_async_control()`, `cros_ucsi_sync_control()`, recovery worker `cros_ucsi_write_timeout()`, event notifier `cros_ucsi_event()`, and `cros_ucsi_ops`.
- **Dependencies:** ChromeOS EC command/proto headers, `cros_usbpd_notify`, core `ucsi.h`, Type-C mode-selection helpers, workqueues, and platform-driver plumbing for ACPI/OF.
- **Integration role:** Implements UCSI register access over EC commands and converts ChromeOS EC PD notifications into `ucsi_notify_common()` / `ucsi_resume()` calls. It also adds mode-selection hooks for partner altmodes.
- **Risks:** Timeout recovery is stateful and intentionally aggressive: `-EBUSY` from the EC is treated like a timeout and schedules delayed recovery/ACK attempts. `struct cros_ucsi_data` includes `complete` and `flags` fields that are unused here, which suggests leftover or planned synchronization state.
- **Study notes:** The key transport split is simple: reads go through `EC_CMD_UCSI_PPM_GET`, writes through `EC_CMD_UCSI_PPM_SET`, and async events come from EC notifiers rather than direct IRQs. The PM `.complete()` callback is important because resume is intentionally deferred until the parent EC transport is alive.
