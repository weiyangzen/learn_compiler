# Research: sources/bpf-next/drivers/ptp/Kconfig

Source group: `group-003113-d4e34b6b902b`
Grouped report: `Docs/researches/groups/group-003113-d4e34b6b902b_research.md`

## `sources/bpf-next/drivers/ptp/Kconfig`
Purpose: Kconfig menu for the PTP clock subsystem and specific PHC drivers.

Important symbols/configuration: `PTP_1588_CLOCK` is the core subsystem toggle; `PTP_1588_CLOCK_OPTIONAL` is a dependency shim for drivers that can build against dummy helpers when core PTP is off; per-driver symbols gate hardware support like `PTP_1588_CLOCK_IDTCM`, `PTP_DFL_TOD`, `PTP_1588_CLOCK_KVM`, etc.

Dependencies: ties PTP core to `NET`, `POSIX_TIMERS`, `PPS`, `NET_PTP_CLASSIFY`, and per-platform requirements like `PCI`, `I2C`, `PHYLIB`, `ARCH_SUPPORTS_INT128`.

Integration role: build-time switchboard for the files under `drivers/ptp`, controlling whether drivers become built-ins/modules and enforcing architecture/subsystem constraints.

Risks: `PTP_1588_CLOCK_OPTIONAL` exists specifically to avoid core-vs-driver link mode mismatches; drivers that ignore it can create invalid built-in/module combinations.

Study notes: this file shows the supported PTP hardware scope and the intended dependency model more clearly than the C files.
