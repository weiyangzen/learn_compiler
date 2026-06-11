# Research: sources/bpf-next/tools/sched_ext/include/bpf-compat/gnu/stubs.h

Source group: `group-004568-d7b6571aca44`
Grouped report: `Docs/researches/groups/group-004568-d7b6571aca44_research.md`

## `sources/bpf-next/tools/sched_ext/include/bpf-compat/gnu/stubs.h`
A deliberate empty compatibility header used to short-circuit accidental inclusion of the system `gnu/stubs.h` during BPF compilation. Its purpose is to avoid build failures when Clang’s include search would otherwise pull in glibc’s multilib-dependent `stubs-32.h`/`stubs-64.h`. Integration role is purely include-path shadowing in the BPF compile pipeline. Study note: this is build hygiene, not runtime logic.
