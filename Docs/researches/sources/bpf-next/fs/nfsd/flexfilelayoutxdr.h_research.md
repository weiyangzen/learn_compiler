# Research: sources/bpf-next/fs/nfsd/flexfilelayoutxdr.h

Source group: `group-003617-c93f6f50beb2`
Grouped report: `Docs/researches/groups/group-003617-c93f6f50beb2_research.md`

## `sources/bpf-next/fs/nfsd/flexfilelayoutxdr.h`
- Purpose: defines the flex-files layout/deviceinfo payload structs and encoder prototypes.
- Important symbols: flag constants `FF_FLAGS_NO_LAYOUTCOMMIT`, `FF_FLAGS_NO_IO_THRU_MDS`, `FF_FLAGS_NO_READ_IO`; `struct pnfs_ff_netaddr`, `pnfs_ff_device_addr`, and `pnfs_ff_layout`.
- Dependencies/configuration: includes `linux/inet.h` for `INET6_ADDRSTRLEN` and `xdr4.h` for NFSv4/XDR types. `FF_NETID_LEN` and `FF_ADDR_LEN` bound encoded transport address strings.
- Integration role: shared schema between pNFS layout construction and XDR emission.
- Risks/study notes: `struct nfs_fh fh` is embedded directly in `pnfs_ff_layout`, so encoder logic must respect its variable `size` field when constructing the opaque handle.
