# Research: sources/bpf-next/drivers/s390/char/hmcdrv_dev.h

Source group: `group-003153-bf3e1be73aca`
Grouped report: `Docs/researches/groups/group-003153-bf3e1be73aca_research.md`

## `sources/bpf-next/drivers/s390/char/hmcdrv_dev.h`
- Purpose: header for the HMC drive misc-device frontend.
- Important symbols/config: `hmcdrv_dev_init` and `hmcdrv_dev_exit`.
- Dependencies/integration: consumed by the HMC drive module init/exit path.
- Risks/study notes: minimal header; all behavior lives in the `.c` file.
