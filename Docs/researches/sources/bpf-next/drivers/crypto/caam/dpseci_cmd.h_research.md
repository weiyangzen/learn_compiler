# Research: sources/bpf-next/drivers/crypto/caam/dpseci_cmd.h

Source group: `group-001227-ffda4e015406`
Grouped report: `Docs/researches/groups/group-001227-ffda4e015406_research.md`

## `sources/bpf-next/drivers/crypto/caam/dpseci_cmd.h`
- Purpose: defines DPSECI Management Complex command/version IDs, packed request/response payload structs, and bitfield helper macros.
- Important symbols: `DPSECI_VER_MAJOR/MINOR`, `DPSECI_CMD_V1/V2`, command IDs like `DPSECI_CMDID_GET_SEC_ATTR`, helpers `dpseci_set_field()`/`dpseci_get_field()`, and payload layouts such as `struct dpseci_cmd_queue` and `struct dpseci_cmd_congestion_notification`.
- Dependencies: kernel endian types/macros and MC command conventions.
- Integration role: binary contract layer used by `dpseci.c` to speak to firmware.
- Risks: layout and field-size mistakes are ABI bugs. The macros mutate the destination variable with OR logic, so callers must start from zeroed fields.
- Study notes: this is the exact reference for MC payload packing in this subset.
