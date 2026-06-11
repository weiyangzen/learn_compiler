# Research: sources/bpf-next/drivers/scsi/pm8001/Makefile

Source group: `group-003249-2d78470b38af`
Grouped report: `Docs/researches/groups/group-003249-2d78470b38af_research.md`

## `sources/bpf-next/drivers/scsi/pm8001/Makefile`
- **Purpose:** Build rules for the PM8001 SAS/SATA HBA driver.
- **Important symbols/config:** Produces the aggregate `pm80xx.o` when `CONFIG_SCSI_PM8001` is enabled; adds a local include path specifically for `pm80xx_tracepoints.o`.
- **Dependencies/integration:** The module is split across init, SAS transport, control, hardware-interface, and tracepoint compilation units.
- **Risks:** The tracepoint object has a custom include flag, so tracepoint-related refactors can silently depend on this per-object build rule.
- **Study notes:** This file only establishes composition; actual chip access details in the provided subset live in `pm8001_chips.h`.
