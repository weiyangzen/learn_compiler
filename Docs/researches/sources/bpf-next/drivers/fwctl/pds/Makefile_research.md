# Research: sources/bpf-next/drivers/fwctl/pds/Makefile

Source group: `group-001304-ca21238ba8ae`
Grouped report: `Docs/researches/groups/group-001304-ca21238ba8ae_research.md`

## `sources/bpf-next/drivers/fwctl/pds/Makefile`
Purpose: build file for the AMD/Pensando PDS fwctl backend.

Important symbols/configuration: `obj-$(CONFIG_FWCTL_PDS) += pds_fwctl.o` and `pds_fwctl-y += main.o`.

Dependencies/integration: only built when `CONFIG_FWCTL_PDS` is enabled.

Risks/study notes: standard vendor kbuild file.
