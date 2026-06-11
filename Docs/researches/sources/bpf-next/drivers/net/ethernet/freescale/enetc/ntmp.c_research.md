# Research: sources/bpf-next/drivers/net/ethernet/freescale/enetc/ntmp.c

Source group: `group-002453-a998e19a65d5`
Grouped report: `Docs/researches/groups/group-002453-a998e19a65d5_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/enetc/ntmp.c`
- Purpose: NTMP 2.0 library for ENETC4-style table management over a generic NETC CBDR, currently implementing MAFT and RSST operations.
- Important symbols/configuration: `ntmp_init_cbdr()` allocates a 128-byte-aligned ring plus per-entry software CBD metadata and enables the ring; `netc_xmit_ntmp_cmd()` submits one command synchronously and validates writeback status; `ntmp_maft_add/query/delete_entry()` manage MAC address filter table entries; `ntmp_rsst_update/query_entry()` manage the fixed 64-entry RSS table; request/response headers are built by `ntmp_fill_request_hdr()` and related helpers.
- Dependencies/integration: ENETC4 PF code uses this through `struct ntmp_user` and `enetc4_setup_cbdr()`; relies on `linux/fsl/netc_global.h` types/register helpers and private NTMP header definitions not shown here.
- Risks/study notes: ring usage is mutex-protected and currently assumes a single command ring; data buffers are separately DMA-allocated per command and aligned to 32 bytes; only a small table subset is implemented in the visible code, but the helper structure clearly anticipates more NTMP tables and access methods.
