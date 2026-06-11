# Research: sources/bpf-next/arch/s390/kernel/ftrace.h

Source group: `group-000867-903049a48928`
Grouped report: `Docs/researches/groups/group-000867-903049a48928_research.md`

## `sources/bpf-next/arch/s390/kernel/ftrace.h`
- Defines the packed hotpatch trampoline layout shared by the ftrace backend and linker-script-provided trampoline regions.
- Integration note: field order and packing are effectively ABI between generated code and runtime patching logic, so this header is small but critical.
