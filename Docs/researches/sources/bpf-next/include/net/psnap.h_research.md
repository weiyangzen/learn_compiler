# Research: sources/bpf-next/include/net/psnap.h

Source group: `group-003838-6a3314740f0e`
Grouped report: `Docs/researches/groups/group-003838-6a3314740f0e_research.md`

## `sources/bpf-next/include/net/psnap.h`
- Purpose: registration API for SNAP protocol clients.
- Important symbols: `register_snap_client`, `unregister_snap_client`.
- Dependencies: forward declarations only.
- Integration role: lets protocol modules bind a receive callback for a specific SNAP descriptor on top of datalink framing.
- Risks/study notes: the header exposes no lifetime or locking rules; callback signature includes both current and original device, so clients likely see bridged/redirected traffic contexts.
