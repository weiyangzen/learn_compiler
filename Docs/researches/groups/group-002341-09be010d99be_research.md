## `sources/bpf-next/drivers/mtd/nand/raw/nand_base.c`
- Purpose: the generic raw NAND core for MTD. It owns target selection, read/write/erase command helpers, ECC read/write flows, device detection, interface timing negotiation, DT parsing, suspend/resume, and MTD callback wiring.
- Important symbols/configuration: `dist3_pairing_scheme`; exported op helpers like `nand_read_page_op()`, `nand_prog_page_op()`, `nand_erase_op()`, `nand_status_op()`; parser/splitting logic in `nand_op_parser_exec_op()`; scan lifecycle in `nand_scan_ident()`, `nand_scan_tail()`, `nand_scan_with_ids()`; ECC setup in `nand_set_ecc_on_host_ops()`, `nand_set_ecc_soft_ops()`, `nand_ecc_choose_conf()`.
- Dependencies: `mtd_info`/MTD OOB layout APIs, `nand_device`/`nand_controller_ops`, ONFI/JEDEC/manufacturer detection helpers, SW Hamming/BCH ECC backends, DT/OF properties, GPIO R/B and CS descriptors, and legacy controller callbacks for non-`exec_op` drivers.
- Integration role: controller drivers populate `nand_chip` hooks and optionally controller ops; this file turns them into a complete MTD device, chooses timings/ECC policy, probes geometry/IDs, and mediates all data-path operations.
- Risks: a lot of mutable state must stay coherent (`cur_cs`, `pagecache`, `cont_read`, `current_interface_config`, retry mode, secure region list). The code has many cross-products of behavior: legacy vs `exec_op`, small-page vs large-page, SDR vs NVDDR, host/on-die/software ECC, full-page vs subpage, raw vs corrected IO.
- Study notes: follow `nand_scan_with_ids()` -> `nand_scan_ident()` -> `nand_detect()` -> `nand_scan_tail()` for bring-up, and `nand_read_oob()`/`nand_write_oob()` -> `nand_do_*()` -> `chip->ecc.*` -> low-level op helpers for the IO path. `secure-regions` from DT are enforced at runtime by explicit checks, not by partitioning.

## `sources/bpf-next/drivers/mtd/nand/raw/nand_bbt.c`
- Purpose: bad-block-table management for raw NAND, including RAM BBT creation, optional flash-backed mirrored BBTs, reserved-block marking, and BBT updates when blocks wear out.
- Important symbols/configuration: 2-bit encodings in `BBT_BLOCK_*`; table accessors `bbt_get_entry()`/`bbt_mark_entry()`; discovery and load via `search_bbt()`, `read_bbt()`, `read_abs_bbt()`; creation/update via `create_bbt()`, `write_bbt()`, `check_create()`, `nand_update_bbt()`; exported entry points `nand_create_bbt()`, `nand_isbad_bbt()`, `nand_markbad_bbt()`.
- Dependencies: MTD read/write/OOB APIs, `nand_erase_nand()`, `nand_markbad_bbm()`, device geometry from `nand_chip`, and descriptor policy in `nand_bbt_descr`.
- Integration role: `nand_base.c` delegates bad-block queries and updates here once `chip->bbt` exists. This file also reserves BBT storage blocks in-memory so generic erase/write paths can reject them.
- Risks: flash BBT and RAM BBT use different 2-bit meanings, so conversions matter. Version/mirror handling is subtle, ECC bitflips on stored BBTs can trigger rewrites, and `NAND_BBT_NO_OOB` moves markers/version bytes into data space, changing layout assumptions.
- Study notes: the default policy is mirrored flash BBTs near the end of each chip when `NAND_BBT_USE_FLASH` is set; otherwise it scans BBMs into a RAM-only BBT. `mark_bbt_region()` is the protection step that turns BBT storage blocks into reserved blocks in the in-memory map.

## `sources/bpf-next/drivers/mtd/nand/raw/nand_esmt.c`
- Purpose: ESMT manufacturer-specific detection/init hooks layered on top of the generic core.
- Important symbols/configuration: `esmt_nand_decode_id()` uses `nand_decode_ext_id()` and, for SLC parts with at least 5 ID bytes, derives ECC requirements from `id.data[4]`; `esmt_nand_init()` enables `NAND_BBM_FIRSTPAGE | NAND_BBM_SECONDPAGE | NAND_BBM_LASTPAGE`.
- Dependencies: generic decode helpers, `nanddev_set_ecc_requirements()`, and the manufacturer hook interface exported through `esmt_nand_manuf_ops`.
- Integration role: selected through the manufacturer table in `nand_ids.c`; it refines geometry/ECC expectations and broadens BBM search locations for known ESMT quirks.
- Risks: ECC extraction only covers a narrow SLC case and warns on unknown encodings by zeroing `step_size`; downstream ECC selection then depends on how the core handles missing requirements.
- Study notes: this file is intentionally small; the main behavioral impact is the BBM-page policy change, which affects bad-block scanning and BBT construction in the core.

## `sources/bpf-next/drivers/mtd/nand/raw/nand_hynix.c`
- Purpose: Hynix-specific ID decoding, ECC/scrambling requirement extraction, read-retry initialization, model-specific timing hooks, and ONFI param-page fixups.
- Important symbols/configuration: private state in `struct hynix_nand` and `struct hynix_read_retry`; read-retry plumbing in `hynix_nand_setup_read_retry()`, `hynix_read_rr_otp()`, `hynix_mlc_1xnm_rr_init()`; geometry/ECC/scrambling decode in `hynix_nand_decode_id()` and helpers; model quirks in `h27ucg8t2atrbc_choose_interface_config()` and `h27ucg8t2etrbc_init()`.
- Dependencies: generic raw NAND op helpers, manufacturer-private storage helpers, `dist3_pairing_scheme` from `nand_base.c`, ONFI timing helpers, and the manufacturer registration in `nand_ids.c`.
- Integration role: this is the Hynix policy layer for modern parts. It can override interface selection, require scrambling, install read-retry callbacks into `chip->ops`, and adjust pairing behavior for specific MLC/TLC devices.
- Risks: the code is highly datasheet-driven and ID-format-dependent. Visible bug risk: `hynix_nand_rr_init()` iterates over `hynix_mlc_1xnm_rr_otps` but passes `hynix_mlc_1xnm_rr_otps` instead of `&hynix_mlc_1xnm_rr_otps[i]`, so alternate OTP descriptors are not actually tried.
- Study notes: split the file into three concerns when reading it: ID decoding, read-retry OTP extraction with majority voting, and per-model quirks. `hynix_fixup_onfi_param_page()` is a narrow robustness patch for broken ONFI timing-mode reporting.

## `sources/bpf-next/drivers/mtd/nand/raw/nand_ids.c`
- Purpose: the static NAND identification database and manufacturer registry used by generic detection.
- Important symbols/configuration: `nand_flash_ids[]` mixes full-ID entries, legacy ID entries, and extended-ID entries; `nand_manufacturer_descs[]` maps manufacturer IDs to names and optional hook tables; `nand_get_manufacturer_desc()` is the exported lookup helper.
- Dependencies: `internals.h` macros like `LEGACY_ID_NAND`, `EXTENDED_ID_NAND`, `NAND_ECC_INFO`, and manufacturer hook symbols from vendor files.
- Integration role: `nand_detect()` in `nand_base.c` consults this file first. Full-ID entries are intentionally placed before generic IDs so the most specific match wins.
- Risks: ordering is semantic, not cosmetic; adding a generic entry above a full-ID match can regress detection. Geometry/ECC hints in the table are effectively ABI for probe results.
- Study notes: full-ID entries capture modern exceptions that cannot be described by old extended-ID decoding. The manufacturer table is also where vendor hook availability becomes visible to the core.

## `sources/bpf-next/drivers/mtd/nand/raw/nand_jedec.c`
- Purpose: JEDEC parameter-page detection and parsing for NANDs that expose `"JEDEC"` via `READID(0x40)`.
- Important symbols/configuration: `nand_jedec_detect()` reads up to `JEDEC_PARAM_PAGES` copies of the parameter page, validates them with `onfi_crc16()`, extracts model/geometry/OOB/LUN/plane/ECC requirement data, and sets `supports_read_cache` from optional command bits.
- Dependencies: generic read helpers (`nand_readid_op()`, `nand_read_param_page_op()`, `nand_read_data_op()`, `nand_change_read_column_op()`), `sanitize_string()`, JEDEC parameter structs, and `nanddev_set_ecc_requirements()`.
- Integration role: called from `nand_detect()` after table lookup fails or is incomplete; on success it populates `chip->parameters.model`, memory organization, bus width, and ECC requirements before the rest of scan continues.
- Risks: it rounds `pages_per_block` and `blocks_per_lun` with `fls()`-based power-of-two normalization, so malformed or non-power-of-two JEDEC values are coerced rather than preserved. Detection failures after a valid JEDEC ID mostly degrade to “not JEDEC” rather than hard-failing probe.
- Study notes: this path prefers `nand_read_data_op()` for subsequent parameter-page copies when the controller supports data-only reads; otherwise it uses `CHANGE READ COLUMN`. It is a parallel detection path to ONFI, not a post-processing step.
