# Research: sources/bpf-next/drivers/infiniband/sw/siw/iwarp.h

Source group: `group-002009-cd26961d9a7c`
Grouped report: `Docs/researches/groups/group-002009-cd26961d9a7c_research.md`

## `sources/bpf-next/drivers/infiniband/sw/siw/iwarp.h`
- Purpose: Protocol/ABI header for SIW’s iWARP stack, defining MPA/DDP/RDMAP wire constants, control words, and packed header layouts.
- Important symbols: MPA constants (`MPA_KEY_REQ`, `MPA_RR_FLAG_*`, `struct mpa_rr`); common iWARP control header `struct iwarp_ctrl`; opcode extract/set helpers (`__rdmap_get_opcode`, `__rdmap_set_opcode`); concrete FPDU headers (`iwarp_rdma_write`, `iwarp_rdma_rreq`, `iwarp_send`, `iwarp_terminate`); termination-layer/type/code enums; `union iwarp_hdr`.
- Dependencies/config: Includes RDMA CM private-data limits and byteorder headers. Bitfield layout in `struct iwarp_terminate` is endian-dependent via `__LITTLE_ENDIAN_BITFIELD` / `__BIG_ENDIAN_BITFIELD`.
- Integration role: Shared protocol contract for SIW TX/RX logic and any binary/tooling that interprets iWARP FPDUs.
- Risks/study notes: This file is wire-format critical. Bitfield endianness and mask helpers must stay consistent. Several enums use big-endian immediate constants (`cpu_to_be16/32`) rather than host-order values, so callers must not mix them with plain integers carelessly.
