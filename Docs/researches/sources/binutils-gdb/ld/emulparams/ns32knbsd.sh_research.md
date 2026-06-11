# Research: sources/binutils-gdb/ld/emulparams/ns32knbsd.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/ns32knbsd.sh`
Purpose: NetBSD ns32k a.out configuration. Key config: text start `0x1020` or `0x1000`, output `a.out-ns32k-netbsd`, page size, `__DYNAMIC = 0`, `EXTRA_EM_FILE=netbsd`. Dependencies/integration: classic a.out target. Risks/study: executable symbol forces nonshared semantics.
