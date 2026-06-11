# Research: sources/bpf-next/arch/parisc/kernel/perf_event.c

Source group: `group-000804-404d12144bf7`
Grouped report: `Docs/researches/groups/group-000804-404d12144bf7_research.md`

## `sources/bpf-next/arch/parisc/kernel/perf_event.c`
- Purpose: minimal perf-events callchain support for PA-RISC kernel stack unwinding.
- Important symbols/configuration: single function `perf_callchain_kernel`.
- Dependencies: perf core callchain API plus PA-RISC unwind support from `<asm/unwind.h>`.
- Integration role: when perf samples kernel execution, this walks frames from `current` and stores instruction pointers until unwind failure, zero IP, non-kernel text, or perf buffer saturation.
- Risks: ignores the passed `regs` and instead initializes unwind from `current`; that is simple but may limit fidelity in some asynchronous contexts.
- Study notes: this is intentionally small. The main detail is the stop conditions: unwind error, `info.ip == 0`, non-kernel IP, or `perf_callchain_store()` refusal.
