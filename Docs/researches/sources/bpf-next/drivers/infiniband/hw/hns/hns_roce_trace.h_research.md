# Research: sources/bpf-next/drivers/infiniband/hw/hns/hns_roce_trace.h

Source group: `group-001989-6ace521efa5e`
Grouped report: `Docs/researches/groups/group-001989-6ace521efa5e_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hns/hns_roce_trace.h`
- Purpose: tracepoint definitions for HNS RoCE debugging and observability.
- Important symbols/configuration: event classes cover flush heads, WQEs, AEQEs, MR metadata, buffer attributes, and command queue request/response traffic; `TRACE_SYSTEM` is `hns_roce`; `MAX_WQE_SIZE` caps copied WQE trace payloads.
- Dependencies: includes `tracepoint.h`, `string_choices.h`, device/hardware headers, and ends with `define_trace.h` for trace generation.
- Integration role: instrumentation layer for runtime debugging without affecting core logic; especially useful for mailbox, queue contents, and MR/MTR decisions.
- Risks: trace payloads copy potentially large arrays from live buffers; format and copied field layout form a de facto tracing ABI for tooling; the 2025 copyright header suggests this file is newer than surrounding code.
- Study notes: useful for reverse-engineering queue layouts and admin traffic. The `hns_buf_attr` and `hns_mr` traces pair nicely with the MTR/MR logic in `hns_roce_mr.c`.
