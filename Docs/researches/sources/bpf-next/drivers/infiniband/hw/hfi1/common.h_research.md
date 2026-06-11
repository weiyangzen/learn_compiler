# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/common.h

Source group: `group-001980-4cecfae3f60f`
Grouped report: `Docs/researches/groups/group-001980-4cecfae3f60f_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/common.h`
- Purpose: shared kernel/user communication and packet-format header. It defines capability-mask policy plus receive-header flag decoding helpers that user-visible code can rely on.
- Important symbols: capability mask layout (`HFI1_CAP_USER_SHIFT`, `HFI1_CAP_LOCKED_SHIFT`, `HFI1_CAP_WRITABLE_MASK`, `HFI1_CAP_RESERVED_MASK`, `HFI1_CAP_MASK_DEFAULT`, `HFI1_CAP_K2U`) and RHF parsing macros/helpers (`RHF_*`, `rhf_to_cpu()`, `rhf_pkt_len()`, `rhf_rcv_type()`).
- Dependencies: includes `rdma/hfi/hfi1_user.h`, so this header bridges the internal driver and the exported userspace header set.
- Integration role: `driver.c` uses the RHF helpers heavily in the receive fast path; module parameter handling uses the capability policy macros. The bit layout here is effectively a software ABI with userspace.
- Risks: capability bits are split across kernel/user/misc zones inside one word, so policy errors are easy to introduce. RHF decoding assumes exact bit layout and endian handling; mistakes propagate into packet parsing.
- Study notes: the RHF helpers are central to understanding `handle_receive_interrupt*()` and `hfi1_packet` setup in `driver.c`.
