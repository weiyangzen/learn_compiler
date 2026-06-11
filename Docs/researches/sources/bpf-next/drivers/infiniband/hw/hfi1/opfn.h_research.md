# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/opfn.h

Source group: `group-001982-b45305ce3a06`
Grouped report: `Docs/researches/groups/group-001982-b45305ce3a06_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/opfn.h`
- Purpose: interface and protocol notes for OPFN support.
- Important symbols/configuration:
  - Documentation block explains the protocol: BTH1 extended bit, reserved compare-swap address `U64_MAX`, and `IB_WR_OPFN`.
  - `enum hfi1_opfn_codes` currently enumerates `TID_RDMA` only.
  - `struct hfi1_opfn_data` stores per-QP negotiation state and a work item.
  - Public hooks: request worker, response/reply/error handlers, QP init hook, trigger hook, and global init/exit.
- Dependencies: Linux workqueues, verbs headers, RDMAVT QP types.
- Integration role: contract between generic HFI1 QP code and the OPFN implementation in `opfn.c`.
- Risks: protocol is HFI1/OPA-specific and piggybacks on reserved/extended semantics; compatibility depends on both peers implementing it consistently.
- Study notes: the header’s doc comment is the clearest summary of why the implementation uses compare-swap and the special virtual address.
