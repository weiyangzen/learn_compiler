# Research: sources/bpf-next/fs/smb/smbdirect/debug.c

Source group: `group-003672-8a1a65be5eea`
Grouped report: `Docs/researches/groups/group-003672-8a1a65be5eea_research.md`

## `sources/bpf-next/fs/smb/smbdirect/debug.c`
- Purpose: exports a legacy debug/proc-style connection dump for SMB Direct state.
- Important symbols/configuration: `smbdirect_connection_legacy_debug_proc_show()`. Reports negotiated sizes, credit counts, MR state, queue depth, and a few cumulative statistics.
- Dependencies: `seq_file`, `smbdirect_socket`, atomic counters, logging/status helpers from headers.
- Integration role: read-only observability hook for higher SMB layers or proc/debug plumbing outside this subset.
- Risks: output mixes live atomic reads and unlocked plain fields, so snapshots are informational rather than strictly consistent.
- Study notes: useful fields for troubleshooting are `transport status`, `send_credits`, `receive_credits`, `reassembly_data_length`, and MR ready/used counts.
