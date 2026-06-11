# Research: sources/bpf-next/arch/powerpc/lib/Makefile

Source group: `group-000833-3d6c4ed4d6a9`
Grouped report: `Docs/researches/groups/group-000833-3d6c4ed4d6a9_research.md`

## `sources/bpf-next/arch/powerpc/lib/Makefile`
Build wiring for PowerPC library code, including optimized assembly, code-patching/fixup infrastructure, and optional selftests. Notable configuration is deliberate removal of stack protector/ftrace/KASAN/KCSAN from `code-patching.o`, `feature-fixups.o`, and `restart_table.o`, plus feature-gated object lists for 32-bit, 64-bit, Altivec, qspinlocks, and selftests. Integration role is important for understanding why some objects cannot tolerate instrumentation: real-mode, NMI, and runtime-text-patching constraints drive those choices.
