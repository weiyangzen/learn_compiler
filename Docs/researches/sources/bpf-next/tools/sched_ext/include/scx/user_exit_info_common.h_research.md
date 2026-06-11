# Research: sources/bpf-next/tools/sched_ext/include/scx/user_exit_info_common.h

Source group: `group-004568-d7b6571aca44`
Grouped report: `Docs/researches/groups/group-004568-d7b6571aca44_research.md`

## `sources/bpf-next/tools/sched_ext/include/scx/user_exit_info_common.h`
Shared struct/size definitions for BPF and userspace exit reporting: string lengths and `struct user_exit_info { kind, exit_code, reason, msg; }`. It is the ABI contract between `user_exit_info.bpf.h` and `user_exit_info.h`. Integration role is simple but important because both sides depend on identical layout. Low risk except generator/include skew.
