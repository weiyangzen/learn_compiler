# Research: sources/bpf-next/fs/ceph/mds_client.h

Source group: `group-003555-325b32734d05`
Grouped report: `Docs/researches/groups/group-003555-325b32734d05_research.md`

## `sources/bpf-next/fs/ceph/mds_client.h`
- Purpose: public/internal interface for the CephFS metadata client, defining feature bits, session/request/client state, and exported helpers used by the rest of `fs/ceph`.
- Important symbols: `enum ceph_feature_type` and `CEPHFS_FEATURES_CLIENT_SUPPORTED` describe client-advertised MDS features; `struct ceph_mds_session` models one client<->MDS session; `struct ceph_mds_request` models an in-flight metadata op; `struct ceph_mds_client` is the top-level metadata client state; `struct ceph_path_info` standardizes path-building outputs.
- Configuration/protocol surface: request flag bits such as `CEPH_MDS_R_GOT_UNSAFE`, `CEPH_MDS_R_PARENT_LOCKED`, `CEPH_MDS_R_ASYNC`, and `CEPH_MDS_R_FSCRYPT_FILE` materially affect wire encoding and replay behavior. Session states enumerate the client-side state machine used throughout `mds_client.c`.
- Dependencies: pulls in Ceph wire/message/auth types plus `mdsmap.h`, `metric.h`, `subvolume_metrics.h`, and `super.h`. The header is the coupling point between metadata client logic and capability, quota, fscrypt, and mount/session infrastructure.
- Integration role: defines the shared ABI between `mds_client.c` and sibling CephFS files. The inline request/session helpers (`ceph_mdsc_get_request`, `ceph_mdsc_put_request`, `ceph_mdsc_free_path_info`, `ceph_wait_on_async_create`) are critical small contracts used widely.
- Risks: structure growth changes wire-adjacent bookkeeping and lifetime expectations; many fields are lock-context-sensitive but that discipline is only documented in comments. `ceph_mdsc_free_path_info()` depends on the exact `PATH_MAX`-relative allocation layout created by `ceph_mdsc_build_path()`, so mismatched producers/consumers would break badly.
- Study notes: read the lock-order comment near the top, then map each exported function to the implementation in `mds_client.c`; the header is a good index for the subsystem.
