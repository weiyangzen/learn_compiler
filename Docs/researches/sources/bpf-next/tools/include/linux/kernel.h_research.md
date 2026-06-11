# Research: sources/bpf-next/tools/include/linux/kernel.h

Source group: `group-004419-4a0f10ed4d90`
Grouped report: `Docs/researches/groups/group-004419-4a0f10ed4d90_research.md`

## `sources/bpf-next/tools/include/linux/kernel.h`
Purpose: broad userspace substitute for common kernel utility macros and declarations. Important symbols: `PERF_ALIGN`, `max`, `min`, `clamp`, `ARRAY_SIZE`, endian-conversion macros, `BUG_ON`/`BUG`, `_RET_IP_`, and declarations for `vscnprintf`/`scnprintf`; it also includes `panic.h`, `math.h`, `container_of.h`, and build-bug/compiler helpers. Integration role: this is a central compatibility header used by lists, hash tables, and many shared sources. Risk/study note: several “kernel” behaviors are simplified or stubbed (`synchronize_rcu`, GFP context), so semantics are compile-compatible rather than kernel-equivalent.
