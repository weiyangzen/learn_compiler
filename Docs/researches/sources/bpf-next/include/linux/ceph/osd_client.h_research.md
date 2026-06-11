# Research: sources/bpf-next/include/linux/ceph/osd_client.h

Source group: `group-003748-f9c6bba53dea`
Grouped report: `Docs/researches/groups/group-003748-f9c6bba53dea_research.md`

## `sources/bpf-next/include/linux/ceph/osd_client.h`
Purpose: OSD data path API and state for requests, lingering watches/notifies, per-OSD connections, sparse-read handling, object targeting, request op descriptions, and helper builders. It depends on `osdmap.h`, `messenger.h`, `auth.h`, `pagelist.h`, and many MM/block types; integration is the core RADOS I/O client, and study should focus on `ceph_osd_request`, flexible-array `r_ops`, target remapping state, linger/watch lifecycle, and the many data-attachment helpers that must stay consistent with wire op encoding.
