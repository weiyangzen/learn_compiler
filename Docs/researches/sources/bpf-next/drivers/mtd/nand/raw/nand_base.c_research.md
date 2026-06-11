# Research: sources/bpf-next/drivers/mtd/nand/raw/nand_base.c

Source group: `group-002341-09be010d99be`
Grouped report: `Docs/researches/groups/group-002341-09be010d99be_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/nand_base.c`
- Purpose: the generic raw NAND core for MTD. It owns target selection, read/write/erase command helpers, ECC read/write flows, device detection, interface timing negotiation, DT parsing, suspend/resume, and MTD callback wiring.
- Important symbols/configuration: `dist3_pairing_scheme`; exported op helpers like `nand_read_page_op()`, `nand_prog_page_op()`, `nand_erase_op()`, `nand_status_op()`; parser/splitting logic in `nand_op_parser_exec_op()`; scan lifecycle in `nand_scan_ident()`, `nand_scan_tail()`, `nand_scan_with_ids()`; ECC setup in `nand_set_ecc_on_host_ops()`, `nand_set_ecc_soft_ops()`, `nand_ecc_choose_conf()`.
- Dependencies: `mtd_info`/MTD OOB layout APIs, `nand_device`/`nand_controller_ops`, ONFI/JEDEC/manufacturer detection helpers, SW Hamming/BCH ECC backends, DT/OF properties, GPIO R/B and CS descriptors, and legacy controller callbacks for non-`exec_op` drivers.
- Integration role: controller drivers populate `nand_chip` hooks and optionally controller ops; this file turns them into a complete MTD device, chooses timings/ECC policy, probes geometry/IDs, and mediates all data-path operations.
- Risks: a lot of mutable state must stay coherent (`cur_cs`, `pagecache`, `cont_read`, `current_interface_config`, retry mode, secure region list). The code has many cross-products of behavior: legacy vs `exec_op`, small-page vs large-page, SDR vs NVDDR, host/on-die/software ECC, full-page vs subpage, raw vs corrected IO.
- Study notes: follow `nand_scan_with_ids()` -> `nand_scan_ident()` -> `nand_detect()` -> `nand_scan_tail()` for bring-up, and `nand_read_oob()`/`nand_write_oob()` -> `nand_do_*()` -> `chip->ecc.*` -> low-level op helpers for the IO path. `secure-regions` from DT are enforced at runtime by explicit checks, not by partitioning.
