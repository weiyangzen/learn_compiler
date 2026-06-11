# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/trace.h

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/trace.h`
Purpose: ABI for the tiny tracing facility used by EBB tests. Important symbols/config: trace type IDs, packed-ish `struct trace_entry { u8 type; u8 length; u8 data[]; }`, `struct trace_buffer`, and public logging/printing APIs; depends on `utils.h` for `u8/u64/bool`. Integration role: shared contract between tracing producers and printers. Risks/study notes: payload length is hard-limited to 255 bytes, and the in-memory layout is part of the printer/allocator contract.
