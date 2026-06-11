# Research: sources/binutils-gdb/ld/emulparams/crislinux.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/crislinux.sh`
Purpose: Linux/MMU CRIS ELF configuration. Key config: shared-script generation, text/data/bss symbol provisioning, text start `0x80000`, common/max page sizes, `NO_SMALL_DATA=yes`. Dependencies/integration: userland simplification of the embedded CRIS ELF setup. Risks/study: comments note `--gc-sections` implications for start symbols; this file intentionally avoids some embedded tricks.
