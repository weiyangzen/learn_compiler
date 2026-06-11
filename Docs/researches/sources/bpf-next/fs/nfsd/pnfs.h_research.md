# Research: sources/bpf-next/fs/nfsd/pnfs.h

Source group: `group-003621-e621f6c7ea4b`
Grouped report: `Docs/researches/groups/group-003621-e621f6c7ea4b_research.md`

## `sources/bpf-next/fs/nfsd/pnfs.h`
- Purpose: declarations for pNFS/NFSv4 layout support. It defines layout operation callbacks, device-id mapping structures, and public entrypoints used when layout state is enabled.
- Important symbols: `struct nfsd4_layout_ops` with operation hooks for `getdeviceinfo`, `layoutget`, `layoutcommit`, and client fencing; `struct nfsd4_deviceid_map`; exported tables like `nfsd4_layout_ops[]` and layout-type-specific ops (`bl_layout_ops`, `scsi_layout_ops`, `ff_layout_ops`) under config guards.
- Integration role: ties NFSv4 state handling (`state.h`) to pNFS-specific XDR (`xdr4.h`) and export/superblock operations. Entry points like `nfsd4_preprocess_layout_stateid`, `nfsd4_insert_layout`, `nfsd4_return_*_layouts`, and `nfsd4_set_deviceid` are the handoff points from compound operation processing.
- Configuration: split between `CONFIG_NFSD_V4` for type/prototype visibility and `CONFIG_NFSD_PNFS` for runtime helpers. Non-pNFS builds receive no-op stubs for setup/teardown and layout-return helpers.
- Risks: only interfaces are visible here, but they are highly stateful and callback-heavy. Layout fencing/backoff (`MAX_FENCE_DELAY`) suggests retry behavior that can materially affect client-visible failover and recall semantics.
- Study notes: this header is small but important for boundaries. Use it to identify where generic NFSv4 state code hands off to layout-type-specific implementations.
