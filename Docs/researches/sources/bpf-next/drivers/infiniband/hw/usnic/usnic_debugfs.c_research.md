# Research: sources/bpf-next/drivers/infiniband/hw/usnic/usnic_debugfs.c

Source group: `group-002006-7fc7acca3f78`
Grouped report: `Docs/researches/groups/group-002006-7fc7acca3f78_research.md`

## `sources/bpf-next/drivers/infiniband/hw/usnic/usnic_debugfs.c`
Purpose: debugfs observability for build info and live flow state. Important symbols: `usnic_debugfs_init/exit`, `usnic_debugfs_flow_add/remove`, `usnic_debugfs_buildinfo_read`, `flowinfo_read`. Dependencies/integration: reads `usnic_ib_qp_grp_flow` state under `qp_grp->lock` and formats transport-specific flow details using transport helpers. Risks/study notes: fixed-size stack buffers (`500`, `512`) rely on bounded formatting; debugfs lifetime must track QP-flow lifetime carefully but the code removes entries explicitly on flow teardown.
