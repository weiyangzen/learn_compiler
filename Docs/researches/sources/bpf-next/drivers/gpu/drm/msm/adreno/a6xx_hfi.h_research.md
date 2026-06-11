# Research: sources/bpf-next/drivers/gpu/drm/msm/adreno/a6xx_hfi.h

Source group: `group-001711-83a89abf67a3`
Grouped report: `Docs/researches/groups/group-001711-83a89abf67a3_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/adreno/a6xx_hfi.h`
- Purpose: packed HFI ABI definitions shared with GMU firmware.
- Important symbols:
  - Queue ABI: `a6xx_hfi_queue_table_header`, `a6xx_hfi_queue_header`, `a6xx_hfi_queue`.
  - Header parsing macros: `HFI_HEADER_ID`, `HFI_HEADER_SIZE`, `HFI_HEADER_SEQNUM`.
  - Message IDs and payload structs for init, FW version, perf tables, BW table, ACD, feature control, generic table messages, GX/BW vote, and slumber prep.
  - Table ABI: `a6xx_hfi_table_entry`, `a6xx_hfi_table`, `HFI_TABLE_*`.
  - Feature IDs under `HFI_H2F_FEATURE_CTRL`, which define the firmware-visible feature namespace.
- Dependencies: Linux integer/bitfield helpers via included driver headers; consumed directly by `a6xx_hfi.c` and any code that fills HFI payloads.
- Integration role: this header is the contract layer; field order, packing, and array sizes define what the GMU firmware expects on the wire.
- Risks:
  - All structs are `__packed`; even small field changes are ABI-breaking.
  - Fixed-size arrays (`gx_votes[16]`, `cx_votes[4]`, BW matrix sizes, payload size 16) constrain what the C code can safely send/receive.
  - Comments like `FIXME: Do we need this` show some constants are historical rather than obviously validated.
- Study notes: treat this as the HFI schema. When reading `a6xx_hfi.c`, every message helper is just constructing one of these layouts and relying on the header macros here.
