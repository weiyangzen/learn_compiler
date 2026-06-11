# Research: sources/bpf-next/fs/ocfs2/cluster/ocfs2_nodemanager.h

Source group: `group-003639-fbb249368102`
Grouped report: `Docs/researches/groups/group-003639-fbb249368102_research.md`

## `sources/bpf-next/fs/ocfs2/cluster/ocfs2_nodemanager.h`
User/kernel interface constants for the nodemanager: API version, max node count, invalid node number, max name length, and max global heartbeat regions. These constants constrain configfs behavior and interoperability, especially `O2NM_MAX_REGIONS` which the comment warns is DLM compatibility sensitive. Integration role is ABI-level parameterization shared across kernel and userspace tooling. Study notes: small file, but the limits here propagate widely through bitmap sizes and on-disk/over-the-wire assumptions.
