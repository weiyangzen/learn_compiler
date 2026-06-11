# Research: sources/bpf-next/drivers/vdpa/pds/Makefile

Source group: `group-003468-79d1d92fb93e`
Grouped report: `Docs/researches/groups/group-003468-79d1d92fb93e_research.md`

## `sources/bpf-next/drivers/vdpa/pds/Makefile`
Purpose: Kbuild manifest for the AMD/Pensando PDS vDPA driver.

Important symbols/configuration: `obj-$(CONFIG_PDS_VDPA) := pds_vdpa.o`; the final module is composed from `aux_drv.o`, `cmds.o`, `debugfs.o`, and `vdpa_dev.o`.

Dependencies/integration: built only when `CONFIG_PDS_VDPA` is enabled. The split suggests auxiliary-bus probe/bootstrap, adminq command transport, optional debugfs visibility, and vDPA device logic.

Risks/study notes: no tests or extra build conditionals are visible here; debugfs is compiled in unconditionally as part of the module.
