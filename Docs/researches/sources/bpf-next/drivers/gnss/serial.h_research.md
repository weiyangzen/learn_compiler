# Research: sources/bpf-next/drivers/gnss/serial.h

Source group: `group-001304-ca21238ba8ae`
Grouped report: `Docs/researches/groups/group-001304-ca21238ba8ae_research.md`

## `sources/bpf-next/drivers/gnss/serial.h`
Purpose: private shared header for GNSS serdev drivers.

Important symbols: `struct gnss_serial` packages the `serdev_device`, associated `gnss_device`, configured baud `speed`, optional `gnss_serial_ops`, and flexible-array driver data. `enum gnss_serial_pm_state` standardizes OFF/ACTIVE/STANDBY transitions; `gnss_serial_get_drvdata()` exposes the tail storage.

Dependencies/integration: consumed by `serial.c`, `mtk.c`, and `ubx.c`; exports the shared PM ops and allocation/registration helpers.

Risks/study notes: driver-private storage is raw flexible-array memory, so subdrivers must size and cast it correctly. No locking or refcounting primitives live here.
