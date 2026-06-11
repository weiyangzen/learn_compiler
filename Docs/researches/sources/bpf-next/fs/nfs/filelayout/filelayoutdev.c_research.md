# Research: sources/bpf-next/fs/nfs/filelayout/filelayoutdev.c

Source group: `group-003609-b6f73367f036`
Grouped report: `Docs/researches/groups/group-003609-b6f73367f036_research.md`

## `sources/bpf-next/fs/nfs/filelayout/filelayoutdev.c`
- Purpose: decodes GETDEVICEINFO payloads, manages file-layout deviceid objects, and maps logical stripes to concrete data servers and DS filehandles.
- Important symbols: `nfs4_fl_alloc_deviceid_node()`, `nfs4_fl_free_deviceid()`, `nfs4_fl_put_deviceid()`, `nfs4_fl_calc_j_index()`, `nfs4_fl_calc_ds_index()`, `nfs4_fl_select_ds_fh()`, `nfs4_fl_prepare_ds()`.
- Device decode path: parses stripe count, stripe indices, multipath lists, and DS addresses from XDR; validates limits against `NFS4_PNFS_MAX_*`; interns DS endpoints via `nfs4_pnfs_ds_add()`.
- DS selection: `nfs4_fl_calc_j_index()` computes the stripe slot for a file offset; `nfs4_fl_calc_ds_index()` maps it through decoded stripe indices; `nfs4_fl_select_ds_fh()` chooses the per-DS filehandle depending on sparse/dense layout rules.
- Connection handling: `nfs4_fl_prepare_ds()` lazily connects to DS clients, marks deviceids unavailable on connection failures, and returns `NULL` when the DS cannot be used.
- Configuration: module params `dataserver_timeo` and `dataserver_retrans` tune DS RPC retry timing/retransmission behavior.
- Risks/study notes: the decoder has several hard validation points because malformed layout/device info can otherwise lead to invalid stripe-to-DS indexing. This file pairs directly with `filelayout_check_deviceid()` in `filelayout.c`.
