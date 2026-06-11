# Research: sources/bpf-next/tools/perf/scripts/python/powerpc-hcalls.py

Source group: `group-004537-52e621a93d80`
Grouped report: `Docs/researches/groups/group-004537-52e621a93d80_research.md`

## `sources/bpf-next/tools/perf/scripts/python/powerpc-hcalls.py`
- Purpose: accumulates PowerPC hypervisor-call latency statistics and prints count/min/max/average per opcode at trace end.
- Important symbols/config: `output` stores aggregate timings, `d_enter` tracks entry timestamps per CPU/opcode, and `hcall_table` maps numeric opcodes to names.
- Dependencies/integration: consumes `powerpc__hcall_entry` and `powerpc__hcall_exit` perf callbacks; uses `nsecs()` from perf Python utilities.
- Risks/study notes: matching is keyed only by `(cpu, opcode)`, so nested/reentrant identical hcalls on one CPU would overwrite state; unmatched exits are silently ignored.
