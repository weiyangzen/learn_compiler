# Research: sources/bpf-next/drivers/s390/block/dasd_eckd.h

Source group: `group-003152-83fefa28f5c3`
Grouped report: `Docs/researches/groups/group-003152-83fefa28f5c3_research.md`

## `sources/bpf-next/drivers/s390/block/dasd_eckd.h`

Purpose: hardware/protocol header for ECKD DASD. It defines CCW opcodes, PSF/DSO suborders, response codes, attention message formats, geometry/configuration structures, feature/result payloads, extent-pool data, alias/PAV bookkeeping types, and the private per-device state layout.

Important symbols/configuration:
- CCW opcodes such as `DASD_ECKD_CCW_DEFINE_EXTENT`, `...LOCATE_RECORD[_EXT]`, `...READ/WRITE[_MT/_CKD/_KD]`, `...PFX`, `...RCD`, `...DSO`.
- Control constants: `FCX_MAX_DATA_FACTOR`, `DASD_ECKD_RCD_DATA_SIZE`, `DASD_ECKD_MAX_BLOCKS`, `DASD_ECKD_RAS_EXTS_MAX`, CUIR/OOS message codes.
- Wire-format structs: `DE_eckd_data`, `LO_eckd_data`, `LRE_eckd_data`, `PFX_eckd_data`, `eckd_count`, `ch_t`, `chr_t`.
- Device/config query layouts: `dasd_eckd_characteristics`, `dasd_ned`, `dasd_sneq`, `vd_sneq`, `dasd_gneq`, `dasd_rssd_*`, `dasd_psf_*`, `dasd_dso_ras_*`.
- Alias/PAV state: `alias_root`, `alias_server`, `alias_lcu`, `alias_pav_group`, `dasd_conf`, `dasd_conf_data`, `dasd_eckd_private`.

Dependencies:
- Consumed directly by `dasd_eckd.c` and `dasd_eer.c`.
- Relies on Linux/s390 integer types and the broader DASD core types declared elsewhere (`dasd_device`, `dasd_ccw_req`, `attrib_data_t`, `dasd_uid`).

Integration role:
- This header is the ECKD binary contract. The packed structs are what gets DMA’d to and from the storage subsystem, and `dasd_eckd_private` is the discipline-local state shared across probing, path events, and I/O construction.

Risks:
- Bitfields plus `__packed` are ABI-critical and architecture-sensitive; any layout drift would break device commands.
- Many fields are hardware-defined but sparsely self-describing, so wrong interpretation of a single bit can misconfigure permissions, timestamps, path handling, or extent operations.
- The large private struct mixes protocol state, topology state, feature caches, and counters, so invariants depend on disciplined initialization/clearing in the .c file.

Study notes:
- Keep this header open when reading `dasd_eckd.c`; most of the driver logic is just populating these structures.
- Focus first on `DE_eckd_data`, `LO_eckd_data`, `LRE_eckd_data`, `PFX_eckd_data`, and `dasd_eckd_private`; they explain most runtime behavior.
