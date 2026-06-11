# Research: sources/bpf-next/drivers/crypto/caam/dpseci.h

Source group: `group-001227-ffda4e015406`
Grouped report: `Docs/researches/groups/group-001227-ffda4e015406_research.md`

## `sources/bpf-next/drivers/crypto/caam/dpseci.h`
- Purpose: public C API for controlling DPSECI objects and describing their attributes, queues, destinations, SEC capabilities, and congestion notifications.
- Important symbols/configuration: queue count limit `DPSECI_MAX_QUEUE_NUM`, object/queue option flags, `enum dpseci_dest`, `struct dpseci_rx_queue_cfg/attr`, `struct dpseci_tx_queue_attr`, `struct dpseci_sec_attr`, congestion mode flags, and `struct dpseci_congestion_notification_cfg`.
- Dependencies: basic integer/kernel types and the MC I/O forward declaration.
- Integration role: external interface consumed by DPAA2 CAAM code and backed by `dpseci.c`.
- Risks: several fields have meaning only when paired with specific option bits; callers must respect those contracts because the implementation does not enforce deep validation.
- Study notes: the comments are substantive and effectively part of the API contract.
