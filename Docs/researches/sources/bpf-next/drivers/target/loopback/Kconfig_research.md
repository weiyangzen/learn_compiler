# Research: sources/bpf-next/drivers/target/loopback/Kconfig

Source group: `group-003355-13f4bb86cae7`
Grouped report: `Docs/researches/groups/group-003355-13f4bb86cae7_research.md`

## `sources/bpf-next/drivers/target/loopback/Kconfig`
- Purpose: Kconfig entry for the loopback target fabric.
- Important symbols/config: `config LOOPBACK_TARGET`, `tristate`, depends on `SCSI`, module help text says the module is a virtual SAS target / Linux SCSI loopback fabric.
- Dependencies/integration/risk/study: build-time gate only; notable that runtime code in `tcm_loop.c` also supports FCP and iSCSI protocol IDs, while the prompt text markets it primarily as SAS loopback.
