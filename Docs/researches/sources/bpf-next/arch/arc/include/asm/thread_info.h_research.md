# Research: sources/bpf-next/arch/arc/include/asm/thread_info.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/asm/thread_info.h`
Defines ARC `thread_info`, stack sizing, `current_thread_info()`, and TIF flag numbers/masks. Important config tie-in is `CONFIG_16KSTACKS`, which changes `THREAD_SIZE_ORDER`, and the structure contains `ksp`, `cpu`, TLS pointer, and task pointer. Integration role is entry, scheduling, and low-level return-to-user work flags. Risk: comments stress cacheline/assembly offset sensitivity.
