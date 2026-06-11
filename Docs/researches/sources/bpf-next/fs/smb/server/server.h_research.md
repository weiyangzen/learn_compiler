# Research: sources/bpf-next/fs/smb/server/server.h

Source group: `group-003669-e8e093a8a44a`
Grouped report: `Docs/researches/groups/group-003669-e8e093a8a44a_research.md`

## `sources/bpf-next/fs/smb/server/server.h`
- Purpose: declares server-global configuration/state and public control helpers.
- Important symbols: server state enum, config-string indices, and `struct ksmbd_server_config`, which holds protocol limits, signing/auth config, domain SID, connection limits, runtime timestamps, and three mutable strings (`netbios`, `server string`, `work group`).
- Dependencies: `smbacl.h` for `struct smb_sid`; runtime checks use atomic-ish `READ_ONCE` on `server_conf.state`.
- Integration role: shared control-plane header used by config, stats, and protocol initialization code.
- Risks: `server_conf` is global mutable state accessed across many threads; only some fields are protected by explicit locking in the visible code. String lifetime is manually managed.
- Study notes: use this as the schema for tuning and runtime reporting; the presence of `dh_task`, inflight limits, and interface binding flags hints at broader server control features outside this subset.
