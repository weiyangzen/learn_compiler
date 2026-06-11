# Research: sources/bpf-next/drivers/vdpa/vdpa_user/Makefile

Source group: `group-003468-79d1d92fb93e`
Grouped report: `Docs/researches/groups/group-003468-79d1d92fb93e_research.md`

## `sources/bpf-next/drivers/vdpa/vdpa_user/Makefile`
Purpose: Kbuild manifest for the vDPA userspace device (`vduse`) support in this subset.

Important symbols/configuration: module object `vduse.o` is composed from `vduse_dev.o` and `iova_domain.o`; gated by `CONFIG_VDPA_USER`.

Dependencies/integration: this subset only includes the IOVA-domain side, not `vduse_dev.o`.

Risks/study notes: only partial module sources are visible here, so integration details beyond IOVA-domain support are outside the prompt.
