# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/trace_tx.h

Source group: `group-001986-ddc6f067156c`
Grouped report: `Docs/researches/groups/group-001986-ddc6f067156c_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/trace_tx.h`
- Purpose: defines the `hfi1_tx` tracepoint family for PIO/SDMA transmit activity, queue sleep/wakeup, user SDMA request/completion/header tracing, SDMA engine state, buffer control tables, send completions, and IPoIB TX queue behavior.
- Important symbols: `parse_sdma_flags()`, `print_u32_array()`, `USDMA_HDR_FORMAT`, `SDMA_UREQ_FMT`, `show_usdma_complete_state()`, `hfi1_qpsleepwakeup_template`, `hfi1_sdma_descriptor`, `hfi1_sdma_user_header[_ahg]`, `hfi1_qp_send_completion`, and the IPoIB templates.
- Dependencies: `hfi.h`, `mad.h`, `sdma.h`, `ipoib.h`, `user_sdma.h`, SDMA descriptor field macros, packet header structs, and trace helpers like `DD_DEV_ENTRY`.
- Integration role: central transmit-side diagnostics spanning kernel verbs, user SDMA, and IPoIB; lets developers correlate descriptor programming, request parsing, completion states, and queue backpressure.
- Risks/study notes: some trace events copy variable-length arrays into fixed trace storage, e.g. `hfi1_sdma_user_header_ahg` stores up to 10 `u32`s and assumes caller-bounded `len`. The `CONFIG_HFI1_DEBUG_SDMA_ORDER` split changes trace payload shape, so tooling must handle both variants.
