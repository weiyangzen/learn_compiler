# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/trace.h

Source group: `group-001985-6da968b645f0`
Grouped report: `Docs/researches/groups/group-001985-6da968b645f0_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/trace.h`
- Purpose: umbrella trace include for the HFI1 driver.
- Important symbols: `packettype_name()` / `show_packettype()` provide symbolic decode for RHF receive types.
- Dependencies/integration: includes all trace subsystems in one place: debug, misc, context, IB headers, RC, RX, TX, MMU, iowait, and TID-specific trace definitions. `tid_rdma.c` includes this header directly.
- Risks/study notes: mostly glue, but include composition matters because tracepoint headers depend on shared helpers and `TRACE_INCLUDE_*` patterns.
