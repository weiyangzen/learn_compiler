# Research: sources/bpf-next/arch/x86/include/asm/fsgsbase.h

Source group: `group-000914-ea8e2dfdd91a`
Grouped report: `Docs/researches/groups/group-000914-ea8e2dfdd91a_research.md`

## `sources/bpf-next/arch/x86/include/asm/fsgsbase.h`
Exposes task- and CPU-level FS/GS base read/write interfaces, plus direct `rdfsbase/rdgsbase/wrfsbase/wrgsbase` instructions on x86_64. It bridges ptrace/task state and fast CPU register access, falling back to MSRs when `X86_FEATURE_FSGSBASE` is absent; main study point is current-vs-inactive GS handling and the distinction between task state and hardware state.
