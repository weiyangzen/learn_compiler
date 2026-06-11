# Research: sources/bpf-next/arch/x86/realmode/Makefile

Source group: `group-000953-a64d2a2a0611`
Grouped report: `Docs/researches/groups/group-000953-a64d2a2a0611_research.md`

## `sources/bpf-next/arch/x86/realmode/Makefile`
Build rules for the x86 realmode payload: disables KASAN/KCSAN, builds `init.o` and `rmpiggy.o`, and recursively produces `rm/realmode.bin` for embedding. This is build-pipeline glue for the 16-bit/realmode binary, not runtime logic, but it is important for tracing how the boot-time realmode blob is packaged.
