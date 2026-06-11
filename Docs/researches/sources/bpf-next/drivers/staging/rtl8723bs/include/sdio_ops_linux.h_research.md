# Research: sources/bpf-next/drivers/staging/rtl8723bs/include/sdio_ops_linux.h

Source group: `group-003349-ad2c148a9a70`
Grouped report: `Docs/researches/groups/group-003349-ad2c148a9a70_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/include/sdio_ops_linux.h`
- Purpose/role: Linux-specific SDIO primitive operations. It defines SDIO error sentinel values and prototypes for CMD52 accessors, scalar/block read-write helpers, and IRQ-thread handle registration.
- Risks/study: these functions likely run in tight hardware paths and must follow Linux SDIO host locking rules. Error sentinel constants imply callers may treat failed reads as data, so error propagation should be reviewed carefully.
