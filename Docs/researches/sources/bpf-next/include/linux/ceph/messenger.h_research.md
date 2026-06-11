# Research: sources/bpf-next/include/linux/ceph/messenger.h

Source group: `group-003748-f9c6bba53dea`
Grouped report: `Docs/researches/groups/group-003748-f9c6bba53dea_research.md`

## `sources/bpf-next/include/linux/ceph/messenger.h`
Purpose: transport-layer API and state model for Ceph messenger v1/v2, covering connection callbacks, message/data representations, cursor iteration, connection states/flags, v1/v2 protocol scratch state, and send/recv entry points. Dependencies span crypto, net, workqueues, buffer/pagelist/page/bio/iov types; integration role is the core wire transport under mon/osd/mds clients, and study should emphasize callback contracts, `ceph_msg_data_cursor`, dual-protocol union layout, and concurrency risks around queued messages, socket state, CRC/signing, and sparse reads.
