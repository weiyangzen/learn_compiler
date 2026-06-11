# Research: sources/bpf-next/drivers/platform/x86/siemens/simatic-ipc-batt.c

Source group: `group-003091-bcec58ed085f`
Grouped report: `Docs/researches/groups/group-003091-bcec58ed085f_research.md`

## `sources/bpf-next/drivers/platform/x86/siemens/simatic-ipc-batt.c`
- Purpose: common Siemens CMOS battery-monitoring core. It reads battery state either from GPIOs or a fixed I/O port, caches readings for 24 hours, and exposes them via hwmon.
- Important symbols/configuration: `priv` is a static singleton carrying `devmode`, GPIOs, cached state, and last update time; battery states are represented as pseudo-millivolt levels `3000/2750/0`; `simatic_ipc_batt_probe()` handles multiple device families.
- Dependencies/integration: shared by the hardware-specific adapter modules via exported probe/remove symbols; integrates with GPIO lookup tables, optional I/O port access at `0x404D`, and hwmon registration.
- Risks: singleton `priv` means no safe multi-instance support; the 24-hour cache intentionally delays updates; GPIO meter line polarity depends on `devmode`; removal only unregisters lookup tables because all other resources are devm-managed.
- Study notes: the interesting design choice is treating a 3-state battery health indication as a hwmon voltage input plus low-critical threshold.
