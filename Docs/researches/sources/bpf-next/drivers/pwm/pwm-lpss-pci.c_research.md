# Research: sources/bpf-next/drivers/pwm/pwm-lpss-pci.c

Source group: `group-003116-2e40a244382a`
Grouped report: `Docs/researches/groups/group-003116-2e40a244382a_research.md`

## `sources/bpf-next/drivers/pwm/pwm-lpss-pci.c`
- Purpose: PCI transport wrapper for the shared Intel LPSS PWM core.
- Important symbols/config: `pwm_lpss_probe_pci()` enables the PCI device, maps BAR0, selects a `pwm_lpss_boardinfo` from PCI IDs, and delegates to `devm_pwm_lpss_probe()`.
- Dependencies/integration: depends entirely on `pwm-lpss.c` and exported boardinfo structs from the shared namespace `PWM_LPSS`; runtime PM is allowed after probe.
- Risks/study notes: all hardware behavior lives in the shared core; this file is only bus glue plus power-management entry/exit.
