# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_ras_eeprom.c

Source group: `group-001328-d22475b9937e`
Grouped report: `Docs/researches/groups/group-001328-d22475b9937e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_ras_eeprom.c`
- Purpose: persistent bad-page storage backend. It implements EEPROM table layout/versioning, I2C or SMU-backed record access, checksum validation, threshold/RMA state updates, and debugfs rendering of stored RAS records.
- Important symbols/configuration: EEPROM base addresses `EEPROM_I2C_MADDR_0/_4`, table sizes and versions (`RAS_TABLE_HEADER_SIZE`, `RAS_TABLE_RECORD_SIZE`, `RAS_TABLE_VER_V1/V2_1/V3`), signatures `RAS_TABLE_HDR_VAL` / `RAS_TABLE_HDR_BAD`, and ring-style indexing macros like `RAS_INDEX_TO_OFFSET`, `RAS_RI_TO_AI`.
- Layout handling: V1 stores header + records; V2.1 adds a 256-byte RAS-info area (`rma_status`, `health_percent`, `ecc_page_threshold`); V3 is selected for newer UMC IPs. `amdgpu_ras_set_eeprom_table_version()` drives the version choice.
- Key operations: `amdgpu_ras_eeprom_init()`, `amdgpu_ras_eeprom_reset_table()`, `amdgpu_ras_eeprom_read()`, `amdgpu_ras_eeprom_append()`, `amdgpu_ras_eeprom_check()`, and `amdgpu_ras_eeprom_check_and_recover()`. For PMFW-managed systems, parallel wrappers expose `amdgpu_ras_smu_*` accessors instead of raw I2C serialization.
- Serialization details: `__encode_table_header_to_buf()`, `__encode_table_record_to_buf()`, and matching decoders define the byte-level on-EEPROM format. `amdgpu_ras_eeprom_append_table()` implements circular overwrite semantics when the record area fills.
- Dependencies: uses `amdgpu_eeprom_*` I2C helpers, VBIOS/ATOM queries for EEPROM placement, reset-domain semaphores to serialize I/O with reset, DPM/CPER notification hooks, and the core RAS context for thresholds and bad-page counts.
- Integration role: this file is the persistence layer called by RAS recovery/bad-page code in `amdgpu_ras.c`. It also exports debugfs readers so operators can inspect raw EEPROM table contents and capacity.
- Risks: correctness depends on byte-exact serialization, checksum updates, and circular-buffer math. There are many ASIC/VBIOS heuristics in `__get_eeprom_i2c_addr()`. The SMU-backed and raw-EEPROM paths differ meaningfully, so fixes must consider both backends.
- Study notes: follow `amdgpu_ras_eeprom_init()` -> `amdgpu_ras_eeprom_read()` / `append()` -> `amdgpu_ras_eeprom_update_header()`. The most failure-prone areas are threshold transitions to `BADG`, recovery from checksum corruption, and mixed “record count” vs “bad page count” semantics.
