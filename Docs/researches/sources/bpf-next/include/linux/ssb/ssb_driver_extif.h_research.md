# Research: sources/bpf-next/include/linux/ssb/ssb_driver_extif.h

Source group: `group-003815-81e2694e776b`
Grouped report: `Docs/researches/groups/group-003815-81e2694e776b_research.md`

## `sources/bpf-next/include/linux/ssb/ssb_driver_extif.h`
- Purpose / key symbols / deps: External Interface core register map and optional driver API. Defines address-space layout, GPIO register helper macros with `BUILD_BUG_ON`, register offsets/bitfields, watchdog constants, and either real `ssb_extif` APIs or stubs depending on `CONFIG_SSB_DRIVER_EXTIF`.
- Integration / risks / study notes: this abstracts EXTIF-backed GPIO/serial/watchdog/timing services for BCM47xx-era devices. Risks are revision/platform specificity and silent stub behavior when the driver config is off, so callers must treat zero/false results carefully.
