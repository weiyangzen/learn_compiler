# Research: sources/bpf-next/drivers/net/ethernet/mucse/rnpgbe/rnpgbe_mbx.c

Source group: `group-002600-cf3392c24524`
Grouped report: `Docs/researches/groups/group-002600-cf3392c24524_research.md`

## `sources/bpf-next/drivers/net/ethernet/mucse/rnpgbe/rnpgbe_mbx.c`
- Purpose: Implements low-level PF<->firmware mailbox transport over shared memory/control registers.
- Important symbols/configuration: Base-relative accessors `mbx_data_{rd,wr}32()` and `mbx_ctrl_{rd,wr}32()`; lock acquisition via `mucse_obtain_mbx_lock_pf()` polling `MUCSE_MBX_PFU`; sequence-counter handling with `mucse_mbx_get_fwreq/fwack`, `mucse_mbx_inc_pf_req/pf_ack`; transport API `mucse_write_and_wait_ack_mbx()` and `mucse_poll_and_read_mbx()`.
- Dependencies: `rnpgbe_mbx.h`, mailbox layout initialized in `mucse_mbx_info`, Linux polling helpers and bitfield macros.
- Integration role: Sits beneath the firmware command layer; all higher-level commands serialize through this transport.
- Risks: Correctness depends on sequence counters never spuriously returning zero except reset; comments note reset makes counters zero and is treated as error. The file claims some paths may run in IRQ context and uses atomic polling for lock acquisition accordingly.
- Study notes: The mailbox uses two domains: control registers for ownership/request bits and shared memory for counters/payload. Follow reset -> write req -> wait ack -> wait reply.
