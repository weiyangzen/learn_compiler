# Research: sources/bpf-next/fs/dlm/recoverd.h

Source group: `group-003561-5d36c1d0d020`
Grouped report: `Docs/researches/groups/group-003561-5d36c1d0d020_research.md`

## `sources/bpf-next/fs/dlm/recoverd.h`
- Purpose: declarations for the recovery daemon lifecycle helpers.
- Important symbols: `dlm_recoverd_start/stop/suspend/resume`.
- Dependencies: opaque `struct dlm_ls`.
- Integration role: used by lockspace lifecycle and stop/start recovery control.
- Risks: none in-file.
- Study notes: suspend/resume is mutex-based around `ls_recoverd_active`, not thread stop/start.
