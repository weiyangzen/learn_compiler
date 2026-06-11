# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/pio.h

Source group: `group-001983-37dc663a66a9`
Grouped report: `Docs/researches/groups/group-001983-37dc663a66a9_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/pio.h`
- Purpose: public interface and data-model header for PIO send contexts, buffers, credit-return storage, and VL mapping.
- Important symbols/config: send-context types (`SC_KERNEL`, `SC_VL15`, `SC_ACK`, `SC_USER`), release reason bits (`PRC_*`), `struct pio_buf`, `struct send_context`, `struct send_context_info`, `struct credit_return[_base]`, and the `struct pio_vl_map`/`struct pio_map_elem` RCU mapping structures. `INIT_SC_PER_VL` defines the initial kernel-context fanout.
- Dependencies/integration: consumed by `pio.c`, `pio_copy.c`, `qp.c`, and other send-path code. The structure layout matters because `pio_copy.c` and the allocator manipulate `carry`, `qw_written`, and per-CPU counters directly.
- Risks: this header encodes nontrivial invariants in comments rather than types, especially around shadow-ring semantics, group credit returns, and the VL mapping topology.
- Study notes: the large ASCII diagram is useful; it explains the indirection from `dd->pio_map` to per-VL context arrays and why masks are power-of-two rounded.
