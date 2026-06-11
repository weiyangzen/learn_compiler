# Research: sources/bpf-next/drivers/dax/hmem/Makefile

Source group: `group-001255-11d0423a878a`
Grouped report: `Docs/researches/groups/group-001255-11d0423a878a_research.md`

## `sources/bpf-next/drivers/dax/hmem/Makefile`
- Build rules for HMEM DAX support.
- Important symbols/config: comment notes `device_hmem.o` deliberately precedes `dax_hmem.o` for initcall ordering; `CONFIG_DEV_DAX_HMEM_DEVICES` and `CONFIG_DEV_DAX_HMEM` build separate pieces.
- Integration role: ensures the platform-device producer is available before the HMEM DAX consumer.
- Risks / study notes: ordering is explicitly relied upon, so changing object order could alter early-boot discovery behavior.
