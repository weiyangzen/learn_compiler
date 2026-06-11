# Research: sources/bpf-next/net/atm/resources.h

Source group: `group-004026-e3c2ab4e1bfe`
Grouped report: `Docs/researches/groups/group-004026-e3c2ab4e1bfe_research.md`

## `sources/bpf-next/net/atm/resources.h`
- Purpose: declarations for ATM device/resource management and proc/sysfs hooks.
- Important symbols: exports `atm_devs`, `atm_dev_mutex`, `atm_getnames()`, `atm_dev_ioctl()`, proc registration helpers, and sysfs registration prototypes.
- Dependencies: `CONFIG_PROC_FS` gates seq/proc declarations vs stubs.
- Integration role: common infrastructure header shared by most ATM source files.
- Risks: like `common.h`, locking/lifetime rules are implicit rather than documented.
- Study notes: this header is the quickest way to identify global ATM device surfaces outside socket/VCC handling.
