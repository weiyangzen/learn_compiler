# Research: sources/bpf-next/drivers/s390/cio/blacklist.h

Source group: `group-003155-d530593f24c0`
Grouped report: `Docs/researches/groups/group-003155-d530593f24c0_research.md`

## `sources/bpf-next/drivers/s390/cio/blacklist.h`
- Purpose: single-function header for blacklist lookup.
- Important symbols/config: `extern int is_blacklisted(int ssid, int devno);`.
- Dependencies/integration/risks/study notes: small interface used by validation paths elsewhere in `cio`.
