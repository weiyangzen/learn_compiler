# Research: sources/bpf-next/drivers/s390/char/sclp_cpi_sys.h

Source group: `group-003154-9e6fb17a10b8`
Grouped report: `Docs/researches/groups/group-003154-9e6fb17a10b8_research.md`

## `sources/bpf-next/drivers/s390/char/sclp_cpi_sys.h`
- Purpose: small exported interface for CPI submission.
- Important symbols: `sclp_cpi_set_data(const char *system, const char *sysplex, const char *type, u64 level)`.
- Dependencies/integration: lets other kernel code trigger the same CPI request path as sysfs.
- Risks/study notes: no extra ABI beyond the single helper; semantics come entirely from the `.c` file.
