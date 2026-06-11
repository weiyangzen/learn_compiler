# Research: sources/bpf-next/drivers/gnss/serial.c

Source group: `group-001304-ca21238ba8ae`
Grouped report: `Docs/researches/groups/group-001304-ca21238ba8ae_research.md`

## `sources/bpf-next/drivers/gnss/serial.c`
Purpose: reusable serdev-backed GNSS transport layer that bridges GNSS core file ops to a serial device and optional subdriver power-management hooks.

Important symbols: `gnss_serial_allocate()` allocates `struct gnss_serial` plus driver-private tailroom and a `gnss_device`, wires `serdev_device_set_client_ops()`, and parses `current-speed` DT property. `gnss_serial_open()`/`close()` open the serdev port and coordinate runtime PM; `gnss_serial_write_raw()` does synchronous writes; `gnss_serial_receive_buf()` pushes received bytes into the GNSS core FIFO. Registration helpers `gnss_serial_register()` / `_deregister()` manage runtime PM or direct power toggling.

Dependencies/integration: used by MTK and UBX drivers via `serial.h`; depends on GNSS core exports, serdev, PM runtime, and optional `gnss_serial_ops->set_power`.

Risks/study notes: write path assumes `serdev_device_write()` returns full completion or error; partial positive returns are treated as failure. PM behavior differs by build: with `CONFIG_PM`, runtime PM drives device power; without it, registration/removal call `set_power()` directly.
