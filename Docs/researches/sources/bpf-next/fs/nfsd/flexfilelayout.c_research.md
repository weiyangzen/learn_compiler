# Research: sources/bpf-next/fs/nfsd/flexfilelayout.c

Source group: `group-003617-c93f6f50beb2`
Grouped report: `Docs/researches/groups/group-003617-c93f6f50beb2_research.md`

## `sources/bpf-next/fs/nfsd/flexfilelayout.c`
- Purpose: provides a minimal pNFS flex-files layout implementation where the metadata server and data server are effectively the same endpoint/storage.
- Important symbols: `nfsd4_ff_proc_layoutget()` builds `pnfs_ff_layout`; `nfsd4_ff_proc_getdeviceinfo()` builds `pnfs_ff_device_addr`; `ff_layout_ops` registers the layout callbacks.
- Dependencies/configuration: depends on flexfile XDR encoders from `flexfilelayoutxdr.h`, pNFS helpers like `nfsd4_set_deviceid()`, and RPC socket address formatting via `rpc_ntop()`. No conditional compilation appears in this file.
- Integration role: plugs into the pNFS layout-ops table, allowing NFSv4.1+ clients to receive layout/deviceinfo blobs for flex-files.
- Risks: behavior is intentionally simplified. `layoutget` forces `FF_FLAGS_NO_LAYOUTCOMMIT`, `NO_IO_THRU_MDS`, and `NO_READ_IO`, so it is not a general flex-files server. The READ layout case deliberately perturbs `uid` (`inode->i_uid + 1`) to prevent write permissions, which is protocol-visible and easy to miss in review.
- Study notes: this code is mostly control-plane packaging; actual wire format is in `flexfilelayoutxdr.c`.
