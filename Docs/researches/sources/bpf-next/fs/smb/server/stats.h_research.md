# Research: sources/bpf-next/fs/smb/server/stats.h

Source group: `group-003671-4cf416f4f79b`
Grouped report: `Docs/researches/groups/group-003671-4cf416f4f79b_research.md`

## `sources/bpf-next/fs/smb/server/stats.h`
- Purpose: lightweight per-CPU statistics interface for procfs-visible server counters.
- Important symbols/configuration: counter enum layout, especially request-command slots `KSMBD_COUNTER_FIRST_REQ`..`LAST_REQ`; `struct ksmbd_counters`; inline increment/add/sub/sum helpers; `KSMBD_COUNTER_MAX_REQS` fixed at 19.
- Dependencies: conditional on `CONFIG_PROC_FS`; requires `percpu_counter` support and an external `ksmbd_counters` definition.
- Integration role: lets hot paths such as VFS read/write and request dispatch update stats with near-zero branching cost, while compiling to no-ops without procfs support.
- Risks: command counting silently drops commands `>= 19`; consumers must keep enum layout aligned with procfs presentation.
- Study notes: useful for spotting what the project considers core operational metrics: sessions, tree connections, request volume, and transferred bytes.
