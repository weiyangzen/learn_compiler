# Research: sources/bpf-next/tools/sched_ext/scx_pair.h

Source group: `group-004568-d7b6571aca44`
Grouped report: `Docs/researches/groups/group-004568-d7b6571aca44_research.md`

## `sources/bpf-next/tools/sched_ext/scx_pair.h`
Tiny shared configuration header defining queue bounds: `MAX_QUEUED` and `MAX_CGRPS`, both 4096. These constants shape BPF map sizes in both scheduler logic and userspace initialization. Integration role is simple but capacity-sensitive. Risk: exhaustion directly becomes scheduler failure or overflow behavior.
