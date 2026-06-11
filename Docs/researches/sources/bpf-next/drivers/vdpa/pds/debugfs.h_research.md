# Research: sources/bpf-next/drivers/vdpa/pds/debugfs.h

Source group: `group-003468-79d1d92fb93e`
Grouped report: `Docs/researches/groups/group-003468-79d1d92fb93e_research.md`

## `sources/bpf-next/drivers/vdpa/pds/debugfs.h`
Purpose: declarations for Pensando debugfs helpers.

Important symbols/configuration: exposes root lifecycle, management identity node setup, live device node setup/removal, and reset helper APIs.

Dependencies/integration: shared by `aux_drv.c` and `vdpa_dev.c`.

Risks/study notes: no conditional compilation here, so availability depends on debugfs core behavior rather than local stubs.
