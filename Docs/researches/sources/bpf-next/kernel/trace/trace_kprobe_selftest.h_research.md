# Research: sources/bpf-next/kernel/trace/trace_kprobe_selftest.h

Source group: `group-003951-4572d2aff0f3`
Grouped report: `Docs/researches/groups/group-003951-4572d2aff0f3_research.md`

## `sources/bpf-next/kernel/trace/trace_kprobe_selftest.h`
Purpose: declares the kprobe self-test target function and documents why it lives in a separate translation unit.

Important symbols/configuration: prototype for `kprobe_trace_selftest_target(int a1, ... int a6)`.

Dependencies: none beyond consumers including this header.

Integration role: shared contract between the self-test implementation file and `trace_kprobe.c`.

Risks: minimal; ABI mismatch here would break self-test compilation or probe expectations.

Study notes: the comment is the main value: probeability depends on build flags, not just source shape.
