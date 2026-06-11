# Research: sources/bpf-next/drivers/net/fjes/fjes_trace.h

Source group: `group-002680-96c9e09a49b1`
Grouped report: `Docs/researches/groups/group-002680-96c9e09a49b1_research.md`

## `sources/bpf-next/drivers/net/fjes/fjes_trace.h`
- Purpose: Defines tracepoints for command issuance, buffer share/unshare, debug mode, and stop-request IRQ state transitions.
- Important symbols/config: `TRACE_SYSTEM fjes`, `TRACE_EVENT` blocks for `fjes_hw_issue_request_command`, `fjes_hw_request_info`, share/unshare/debug requests, and `fjes_{txrx_stop_req,stop_req}_irq_{pre,post}`. Includes `TRACE_INCLUDE_PATH` / `TRACE_INCLUDE_FILE`.
- Dependencies: Requires types from `fjes_hw.h`, `fjes_regs.h`, and the kernel tracepoint framework.
- Integration role: Instrumentation layer for debugging the endpoint-sharing protocol and hardware command path without altering control flow.
- Risks:
  - Tracepoint payloads expose raw physical addresses, endpoint statuses, and register fields; useful for debug, but high-volume tracing could be noisy.
  - `TRACE_INCLUDE_PATH` is relative and build-system-sensitive.
- Study notes: The trace events mirror the key state transitions in `fjes_hw.c` and `fjes_main.c`; they are the best guide for runtime observability of this driver.
