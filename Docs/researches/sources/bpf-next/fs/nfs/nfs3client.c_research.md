# Research: sources/bpf-next/fs/nfs/nfs3client.c

Source group: `group-003611-96cd19a35b71`
Grouped report: `Docs/researches/groups/group-003611-96cd19a35b71_research.md`

## `sources/bpf-next/fs/nfs/nfs3client.c`
Provides NFSv3-specific client/server setup, especially ACL client binding and pNFS data-server client creation. Important symbols are `nfsacl_program`, `nfs3_create_server()`, `nfs3_clone_server()`, and `nfs3_set_ds_client()`. Dependencies include common server/client creation, RPC program rebinding, sysfs client linking, netns, and transport/xprt security configuration. Integration role: extends generic server creation with NFSv3 ACL side channels and creates specialized soft/fast-retry data-server clients for pNFS layouts. Risks/study notes: ACL support is disabled if the bind fails or `NFS_MOUNT_NOACL` is set; DS client setup inherits much from the metadata server but conditionally propagates `nconnect`, `noresvport`, and transport security, with TLS downgraded if the MDS client lacks xprtsec policy.
