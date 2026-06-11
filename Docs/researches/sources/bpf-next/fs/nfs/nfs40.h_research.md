# Research: sources/bpf-next/fs/nfs/nfs40.h

Source group: `group-003611-96cd19a35b71`
Grouped report: `Docs/researches/groups/group-003611-96cd19a35b71_research.md`

## `sources/bpf-next/fs/nfs/nfs40.h`
Header for NFSv4.0-specific client pieces. It declares client init/shutdown/callback-pathdown handlers, the `nfs_v4_0_minor_ops` table, and server trunking discovery entry point. Integration role: narrow interface joining NFSv4 common code with the v4.0 minor-version implementation. Study note: all substance is in `nfs40client.c` and `nfs40proc.c`.
