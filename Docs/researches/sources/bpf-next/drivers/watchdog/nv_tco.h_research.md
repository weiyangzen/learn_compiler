# Research: sources/bpf-next/drivers/watchdog/nv_tco.h

Source group: `group-003515-450f3ebdba82`
Grouped report: `Docs/researches/groups/group-003515-450f3ebdba82_research.md`

## `sources/bpf-next/drivers/watchdog/nv_tco.h`
Header defining NV TCO register offsets/macros (`TCO_RLD`, `TCO_TMR`, `TCO_STS`, `TCO_CNT`) plus chipset-specific SMBUS/SMI control bits needed by `nv_tco.c`. Integration role is purely ABI/layout description for port I/O and PCI config manipulation. Study note: the status comments explain why the driver trusts `TCO2TO_STS` instead of `BOOT_STS`, which clarifies reboot-cause handling in the C file.
