# Research: sources/bpf-next/drivers/s390/char/ctrlchar.h

Source group: `group-003153-bf3e1be73aca`
Grouped report: `Docs/researches/groups/group-003153-bf3e1be73aca_research.md`

## `sources/bpf-next/drivers/s390/char/ctrlchar.h`
- Purpose: interface header for shared control-character handling.
- Important symbols/config: `ctrlchar_handle`; tag constants `CTRLCHAR_NONE`, `CTRLCHAR_CTRL`, `CTRLCHAR_SYSRQ`, `CTRLCHAR_MASK`; `struct sysrq_work` under `CONFIG_MAGIC_SYSRQ`.
- Dependencies/integration: depends on tty/sysrq/workqueue headers; callers inspect the tagged high bits to distinguish ordinary returned chars from handler directives.
- Risks/study notes: return-value encoding is compact but easy to misuse if callers forget to mask off `CTRLCHAR_MASK`.
