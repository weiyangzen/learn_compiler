# Research: sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_hw_qp_ctxt.h

Source group: `group-002470-e4a51a0dd486`
Grouped report: `Docs/researches/groups/group-002470-e4a51a0dd486_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_hw_qp_ctxt.h`
- Purpose: defines wire-format queue-pair context layouts for HiNIC send/receive queues and the bitfield packing macros used to program them through the command queue path.
- Important symbols: `struct hinic_qp_ctxt_header`, `struct hinic_sq_ctxt`, `struct hinic_rq_ctxt`, plus `HINIC_*_SET` macros for CEQ attributes, producer/consumer indices, page PFNs, prefetch cache tuning, and block PFNs. `HINIC_Q_CTXT_MAX` ties maximum batched contexts to `HINIC_CMDQ_BUF_SIZE`, so command queue buffer sizing constrains queue context programming.
- Dependencies: uses Linux integer types and `hinic_hw_cmdq.h` for command-buffer sizing. The structs are clearly ABI-facing: fixed-width fields, reserved slots, and explicit PFN shifts imply direct firmware/HW consumption.
- Integration role: this header is the contract between queue management code and firmware when creating/updating SQ/RQ state. The `*_SIZE()` helpers suggest callers build command payloads containing one header plus variable numbers of contexts.
- Risks: heavy macro duplication for SQ/RQ fields makes copy/paste bugs easy; no compile-time packing/asserts are present; PFN shifts (`12` for page, `9` for block) are hardware assumptions that must stay aligned with allocator/page-size code.
- Study notes: map each context field to the queue allocator in `hinic_hw_wq.c` and to any code that sends `hinic_sq_ctxt_block`/`hinic_rq_ctxt_block` through CMDQ.
