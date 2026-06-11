# Research: sources/bpf-next/drivers/scsi/esas2r/atvda.h

Source group: `group-003199-572e5438fa83`
Grouped report: `Docs/researches/groups/group-003199-572e5438fa83_research.md`

## `sources/bpf-next/drivers/scsi/esas2r/atvda.h`
- Purpose: firmware/driver ABI header for ATTO VDA. It defines packed wire structs, request/response layouts, async-event payloads, flash/config/management opcodes, and status codes used everywhere else in `esas2r`.
- Important symbols/configuration: `VDA_FUNC_*` request classes, `RS_*` completion codes, `VDAMGT_*` management subcommands, `atto_vda_req_header` and per-function request structs, `atto_vda_ob_rsp`, `union atto_vda_req`, `union atto_vda_rsp_data`, `atto_vda_cfg_init`, `atto_vda_devinfo{,2}`, `atto_vda_grp_info`, `atto_vda_ae*`, `atto_vda_sge`, and `atto_physical_region_description`.
- Dependencies/integration: consumed by the driver core in `esas2r.h` and all `.c` files to serialize requests into DMA memory and interpret firmware completions/events. `__packed` and explicit little-endian comments are central to binary compatibility.
- ABI notes: there are two scatter/gather formats, legacy SGE (`atto_vda_sge`) and PRD (`atto_physical_region_description`), matching the runtime firmware-version split seen elsewhere. `atto_vda_devinfo2` is explicitly DMA-copied and always little-endian because it exceeds the fixed embedded management payload size.
- Risks: this file is very layout-sensitive; any field-size or packing change is an ABI break. Several identifiers look corrupted or typo-prone (`wpvdadmetricsdatarite_maxio_time`, `crit_pvdafaninfothreshold`). `#define SENSE_DATA_SZ 252;` includes a semicolon, which works in statement context but is fragile in expressions/macros. Many unions alias “status” and “control” views, so caller context must be exact.
- Study notes: map this file in three layers: protocol selectors (`VDA_FUNC_*`, `VDAMGT_*`), transport containers (`atto_vda_*req/rsp`), and domain payloads (device/group/partition/AE/config). The async event union plus management structs explain most higher-level control flow in the rest of the driver.
