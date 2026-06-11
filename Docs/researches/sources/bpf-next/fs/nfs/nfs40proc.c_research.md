# Research: sources/bpf-next/fs/nfs/nfs40proc.c

Source group: `group-003611-96cd19a35b71`
Grouped report: `Docs/researches/groups/group-003611-96cd19a35b71_research.md`

## `sources/bpf-next/fs/nfs/nfs40proc.c`
Defines the NFSv4.0 minor-version operations table and supporting state-management machinery. Important pieces: sequence setup/done helpers for slot handling, async/sync lease renewal (`nfs4_proc_async_renew`, `nfs4_proc_renew`), migration/lease-moved recovery helpers (`_nfs40_proc_get_locations`, `_nfs40_proc_fsid_present`), release-lockowner async RPC handling, open-expired behavior, and the final `nfs_v4_0_minor_ops` structure tying together recovery/state-renewal/sequence policies. Dependencies include NFSv4 common procedure tables, sessions/slots, lease management, delegation/state recovery, and RPC async call ops. Integration role: v4.0 policy layer that plugs into generic NFSv4 code, especially around renewal, recovery, and slot lifecycle. Risks/study notes: v4.0 lacks some newer recovery semantics, so expired-open handling clears delegation stateids aggressively; async renewal intentionally reschedules future renewal from release callbacks; sequence slot ownership must be released exactly once through `nfs40_sequence_free_slot()`.
