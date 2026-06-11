# Research: sources/bpf-next/drivers/s390/char/sclp_tty.h

Source group: `group-003155-d530593f24c0`
Grouped report: `Docs/researches/groups/group-003155-d530593f24c0_research.md`

## `sources/bpf-next/drivers/s390/char/sclp_tty.h`
- Purpose: tiny interface header exporting the singleton tty driver pointer.
- Important symbols/config: `extern struct tty_driver *sclp_tty_driver;`.
- Dependencies/integration/risks/study notes: ties other SCLP/console code to the registered tty instance; no policy or logic here.
