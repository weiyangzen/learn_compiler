# Research: sources/bpf-next/tools/sched_ext/include/scx/user_exit_info.bpf.h

Source group: `group-004568-d7b6571aca44`
Grouped report: `Docs/researches/groups/group-004568-d7b6571aca44_research.md`

## `sources/bpf-next/tools/sched_ext/include/scx/user_exit_info.bpf.h`
Defines the BPF-side shared exit-reporting data path. `UEI_DEFINE()` creates a resizable dump buffer plus a `struct user_exit_info` in `.data`; `UEI_RECORD()` copies reason/message/dump strings from kernel `scx_exit_info` and stores `exit_code`, using a compare-and-swap barrier on `kind` to publish the record. Integration role is structured failure/status propagation from BPF scheduler to userspace monitor. Risk: dump copying is bounded by the userspace-provided `*_dump_len`, so sizing mistakes truncate diagnostics.
