# Research: sources/bcc/tools/bpflist.py

Source group: `group-000079-ccdddd6e3371`
Grouped report: `Docs/researches/groups/group-000079-ccdddd6e3371_research.md`

## `sources/bcc/tools/bpflist.py`
Purpose: inventory current BPF usage by scanning process FDs and optionally open kprobe/uprobe events.
Important symbols/config: `counts[(pid,type)]` aggregates anon-inode BPF FD kinds and optionally probe event counts; verbosity `-v/-vv` controls counting and raw event listing.
Dependencies/integration: user space only; reads `/proc/*/fd`, `/proc/<pid>/comm`, and `/sys/kernel/debug/tracing/{k,u}probe_events`; relies on BCC/USDT imports but only BPF is actually used for helper constants.
Risks/study notes: only recognizes bcc-created probe names matching `_bcc_<pid>`; racey against process exit/FD churn; pinned objects are mentioned in banner but not enumerated in this snippet.
