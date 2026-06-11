# Research: sources/bpf-next/fs/nfs/sysfs.h

Source group: `group-003616-881dd5a7eeda`
Grouped report: `Docs/researches/groups/group-003616-881dd5a7eeda_research.md`

## `sources/bpf-next/fs/nfs/sysfs.h`
- Purpose: Public header for the NFS client sysfs subsystem.
- Important symbols/configuration: Defines `CONTAINER_ID_MAXLEN` and `struct nfs_netns_client`; declares setup/teardown, server add/remove/rename, and RPC-client link helpers.
- Dependencies/integration: Shared by NFS client code that needs to create or move sysfs representations for servers and net namespaces.
- Risks/study notes: The header exposes object-layout details (`kobject`, `nfs_net_kobj`, `identifier`) that must match the lifetime rules implemented in `sysfs.c`.
