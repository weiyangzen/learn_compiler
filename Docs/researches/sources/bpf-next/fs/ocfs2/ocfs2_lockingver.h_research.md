# Research: sources/bpf-next/fs/ocfs2/ocfs2_lockingver.h

Source group: `group-003645-6087a2514463`
Grouped report: `Docs/researches/groups/group-003645-6087a2514463_research.md`

## `sources/bpf-next/fs/ocfs2/ocfs2_lockingver.h`
Purpose: declares the OCFS2 cluster locking protocol version constants.

Important symbols/configuration:
- `OCFS2_LOCKING_PROTOCOL_MAJOR 1`
- `OCFS2_LOCKING_PROTOCOL_MINOR 0`

Dependencies:
- None beyond consumers checking protocol compatibility.

Integration role:
- Tiny but protocol-relevant header for cluster lock negotiation/version checks.

Risks:
- Any change here is a cluster interoperability event, not a local refactor.

Study notes:
- Comments tie version `1.0` to the OCFS2 1.4 initial locking version.
