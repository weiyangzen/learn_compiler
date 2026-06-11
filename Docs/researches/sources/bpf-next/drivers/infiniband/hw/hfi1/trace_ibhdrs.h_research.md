# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/trace_ibhdrs.h

Source group: `group-001985-6da968b645f0`
Grouped report: `Docs/researches/groups/group-001985-6da968b645f0_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/trace_ibhdrs.h`
- Purpose: tracepoint definitions and helper declarations for decoding input/output IB/OPA headers, including TID RDMA packets.
- Important symbols/config: `show_ib_opcode()` includes all TID RDMA opcodes alongside regular RC/UC/UD ones. `hfi1_input_ibhdr_template` and `hfi1_output_ibhdr_template` capture header fields plus a dynamic copy of the extended headers.
- Dependencies/integration: uses `hfi.h` plus formatter/parser helpers implemented in `trace.c`. Both receive-path and transmit-path instrumentation flow through these templates.
- Binary/tooling role: dynamic-array capture of extended headers plus symbolic formatting makes this the main tracepoint ABI for packet inspection.
- Risks/study notes: helper-computed header lengths must remain correct for 9B vs 16B and FM vs IB-local layouts; otherwise trace consumers will see corrupted extended-header dumps.
