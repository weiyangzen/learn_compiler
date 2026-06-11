# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_11_0_8_sh_mask.h

Source group: `group-001501-c6cdbefdc176`
Grouped report: `Docs/researches/groups/group-001501-c6cdbefdc176_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_11_0_8_sh_mask.h`
- Purpose: bit masks and shifts for the MP 11.0.8 register set.
- Important symbols: `MP{0,1}_SMN_C2PMSG_*__CONTENT_*` remain full-width payload fields; `MP{0,1}_SMN_IH_CREDIT` keeps `CREDIT_VALUE` and `CLIENT_ID`; `MP{0,1}_SMN_IH_SW_INT` uses `ID` at bit 0 and `VALID` at bit 8; `MP{0,1}_SMN_IH_SW_INT_CTRL` uses `INT_MASK`/`INT_ACK`; MP1 adds full-width `EXT_SCRATCH0`-`7` `DATA` fields and `FPS_CNT`.
- Dependencies: directly pairs with `mp_11_0_8_offset.h`; the macro naming assumes caller-side bitfield helpers elsewhere.
- Integration role: defines how firmware mailbox payloads, interrupt signaling, and scratch-register data are packed for this ASIC revision.
- Risks and study notes: this header’s interrupt field layout differs from the MP 10.0 SMN-decoded mask header, so version mix-ups can corrupt interrupt programming while still compiling cleanly; the file is flattened and minimally commented, which makes block boundaries harder to read than in older headers.
