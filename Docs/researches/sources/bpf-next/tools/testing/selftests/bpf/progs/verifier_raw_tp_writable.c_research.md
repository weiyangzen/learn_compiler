# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_raw_tp_writable.c

Source group: `group-004600-03f7ba09ea27`
Grouped report: `Docs/researches/groups/group-004600-03f7ba09ea27_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_raw_tp_writable.c`
Single raw-tracepoint-writable negative test ensuring writes into the tracepoint buffer use fixed offsets only. `map_hash_8b` supplies a variable offset loaded from a map value, then `r6` (the writable TP buffer pointer) is advanced by that variable and written through, expecting `invalid variable buffer offset`. Integration role is buffer-access safety coverage for `raw_tracepoint.w`; risk is treating writable event buffers too much like ordinary memory.
