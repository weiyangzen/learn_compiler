# Research: sources/bpf-next/tools/testing/selftests/rseq/rseq-ppc-thread-pointer.h

Source group: `group-004665-739b231ca7b7`
Grouped report: `Docs/researches/groups/group-004665-739b231ca7b7_research.md`

## `sources/bpf-next/tools/testing/selftests/rseq/rseq-ppc-thread-pointer.h`
- Purpose: PowerPC-specific thread pointer accessor from ABI-defined register (`r13` on ppc64, `r2` on 32-bit).
- Important symbols: `rseq_thread_pointer()`.
- Dependencies/integration: chosen by `rseq-thread-pointer.h` under `__PPC__`.
- Risks: assumes SysV/ELF ABI register conventions.
- Study notes: matches the rest of the ppc backend’s explicit ABI awareness.
