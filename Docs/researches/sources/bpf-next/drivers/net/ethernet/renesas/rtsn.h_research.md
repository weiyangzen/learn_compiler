# Research: sources/bpf-next/drivers/net/ethernet/renesas/rtsn.h

Source group: `group-002633-ae21202c2363`
Grouped report: `Docs/researches/groups/group-002633-ae21202c2363_research.md`

## `sources/bpf-next/drivers/net/ethernet/renesas/rtsn.h`
- Purpose: hardware ABI header for the RTSN driver. It defines register offsets, bitfields, descriptor formats, ring sizing constants, and mode enums.
- Important symbols/configuration: `enum rtsn_reg` partitions AXIBMI / TSNMHD / RMSO / RMRO regions; `RTSN_INTERVAL_US` and `RTSN_TIMEOUT_US` define polling timing; `TX_CHAIN_SIZE`/`RX_CHAIN_SIZE` set 1024-entry default rings; `struct rtsn_desc`, `rtsn_ext_desc`, and `rtsn_ext_ts_desc` are packed DMA-visible layouts; `enum DIE_DT` defines descriptor ownership/state encoding.
- Dependencies: consumed directly by `rtsn.c`; assumes Linux endian types and kernel bit helpers.
- Integration role: this file is the contract between software and hardware. Ring formatting, IRQ programming, and timestamp extraction in `rtsn.c` all depend on these exact field encodings.
- Risks: descriptors use 32-bit `dptr` fields, matching the driver’s forced 32-bit DMA mask; any future wider-DMA hardware variant would need ABI changes. Several macros encode raw bit shifts/masks, so misuse is easy.
- Study notes: start with `enum DIE_DT`, then `struct rtsn_*desc`, then register groups around `OCR/OSR`, `TDIS0/RDIS0`, `MPSM/MPIC/MLVC`.
