# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/trace.c

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/trace.c`
Purpose: mmap-backed append-only trace buffer plus human-readable dump helpers for EBB/PMU tests. Key symbols: `trace_buffer_allocate()`, internal `trace_alloc*()`, `trace_log_{reg,counter,string,indent,outdent}()`, `trace_buffer_print()`, and `trace_decode_reg()` for SPR name mapping; depends on [trace.h](sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/trace.h) and libc `mmap/printf`. Integration role: lightweight diagnostics when PMU/EBB tests need structured event traces. Risks/study notes: `struct trace_entry.length` is only `u8`, so long payloads can truncate metadata; `trace_check_bounds()` rejects allocations ending exactly at buffer end; code relies on GNU `void *` arithmetic.
