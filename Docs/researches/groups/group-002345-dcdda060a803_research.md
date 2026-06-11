## `sources/bpf-next/drivers/mtd/nand/raw/xway_nand.c`
- Purpose/integration: platform `builtin_platform_driver` for Lantiq XWAY raw NAND via EBU; programs `EBU_ADDSEL1`, `LTQ_EBU_BUSCON1`, `EBU_NAND_CON`, wires legacy `nand_chip` callbacks (`xway_cmd_ctrl`, `xway_dev_ready`, buffer ops, `xway_select_chip`), defaults DT `lantiq,cs` to CS0 and sets software Hamming ECC in `xway_attach_chip()`.
- Dependencies/risks/study: depends on `linux/mtd/rawnand.h`, platform/OF APIs, and SoC helpers like `ltq_ebu_w32*`, `ebu_lock`; busy-wait loops in `xway_cmd_ctrl()` and manual lock/unlock around chip-select are timing/concurrency sensitive, and `BUG()` on invalid chip select makes assumptions about single-chip use.

## `sources/bpf-next/drivers/mtd/nand/spi/Kconfig`
- Purpose/integration: defines `CONFIG_MTD_SPI_NAND` as the umbrella SPI-NAND framework option; selects `MTD_NAND_CORE`, `MTD_NAND_ECC`, and `SPI_MEM`, and depends on `SPI_MASTER`.
- Dependencies/risks/study: this is the build gate for all files under `drivers/mtd/nand/spi`; note it is tristate, so framework and vendor tables can be modular.

## `sources/bpf-next/drivers/mtd/nand/spi/Makefile`
- Purpose/integration: builds `spinand.o` from `core.o`, `otp.o`, and all listed manufacturer description files when `CONFIG_MTD_SPI_NAND` is enabled.
- Dependencies/risks/study: manufacturer support is compile-time aggregated here; adding a vendor file requires both a table symbol consumed by `core.c` and an entry in this object list.

## `sources/bpf-next/drivers/mtd/nand/spi/alliancememory.c`
- Purpose/integration: registers AllianceMemory manufacturer ID `0x52`, defines cache op variants, OOB layout via `am_ooblayout`, status decoding via `am_ecc_get_status()`, and one chip entry `AS5F34G04SND`.
- Dependencies/risks/study: ECC/OOB sizing is inferred from `mtd->oobsize` (`64/128/256` only), so unsupported OOB sizes fail with `-EINVAL`; comments admit uncertainty around BBM bytes and protected/unprotected OOB chunks.

## `sources/bpf-next/drivers/mtd/nand/spi/ato.c`
- Purpose/integration: ATO vendor table for ID `0x9b`; defines simple quad-capable read/write/update variants, `ato25d1ga_ooblayout`, and one chip `ATO25D1GA`.
- Dependencies/risks/study: no vendor ECC status decoder is provided, so core fallback status interpretation applies; OOB is hard-sliced into four 16-byte sections with first byte reserved for BBM.

## `sources/bpf-next/drivers/mtd/nand/spi/core.c`
- Purpose/integration: main SPI-NAND framework: op template filling, register access, config-cache/target selection, on-die ECC engine plumbing, page/block I/O, direct-map creation, continuous-read/read-retry handling, manufacturer detection/match, probe/remove, and MTD hook registration.
- Dependencies/risks/study: depends heavily on `spi-mem`, generic NAND/MTD APIs, and manufacturer tables from sibling files; key study points are `spinand_match_and_init()`, `spinand_init()`, `spinand_mtd_read()/write()`, and dirmap/ECC interaction. Risks include retry/continuous-read state complexity, per-target cfg cache correctness, and graceful fallback between SSDR and ODTR paths.

## `sources/bpf-next/drivers/mtd/nand/spi/dosilicon.c`
- Purpose/integration: Dosilicon support for manufacturer `0xE5`; defines common x1/x2/x4 cache op variants, `ds35xx_ooblayout`, and two chip descriptors `DS35Q1GA`/`DS35M1GA`.
- Dependencies/risks/study: no custom ECC status reader, so the core uses generic status semantics; layout reserves only 2 BBM bytes in section 0 and assumes four fixed 16-byte OOB slices.

## `sources/bpf-next/drivers/mtd/nand/spi/esmt.c`
- Purpose/integration: ESMT vendor support for IDs `0x8c` and `0xc8`, including flexible section-based OOB math, OTP metadata/lock helpers (`f50l1g41lb_*`), and chip tables spanning 1G/2G parts with optional OTP support.
- Dependencies/risks/study: OTP lock flow toggles config bits, manually issues write/program, then must restore config; notable risk is the apparent inverted `if (!ret) return ret;` / `goto out` patterns in OTP lock, which are suspicious control-flow to re-check during source study.

## `sources/bpf-next/drivers/mtd/nand/spi/fmsh.c`
- Purpose/integration: Fudan Micro (`0xA1`) table with two chips, one simple no-visible-ECC layout (`FM25S01A`) and one custom ECC/OOB/status mapping (`FM25S01BI3`).
- Dependencies/risks/study: same manufacturer ID is also used by `paragon.c`, so matching relies on post-ID device table checks rather than unique manufacturer byte alone; `fm25s01bi3_ecc_get_status()` compresses ranges to upper bounds.

## `sources/bpf-next/drivers/mtd/nand/spi/foresee.c`
- Purpose/integration: FORESEE (`0xCD`) support with one shared free-layout and two ECC status decoders: generic-strength-based for `F35SQA*` and finer-grained range decoding for `F35SQB002G`.
- Dependencies/risks/study: uses `STATUS_ECC_MASK` directly for one family and a custom mask for another; note `F35SQA` reports full configured strength when any correctable bitflips occur, which biases upper layers toward conservative relocation.

## `sources/bpf-next/drivers/mtd/nand/spi/gigadevice.c`
- Purpose/integration: large GigaDevice (`0xC8`) catalog covering many generations, multiple read-variant sets, fine-grained ECC decoders, optional continuous read support (`gd5fxgm9_set_continuous_read()`), and manufacturer private state `struct gigadevice_priv`.
- Dependencies/risks/study: tightly coupled to core continuous-read logic and extra status register reads (`0xf0`, opcode `0x7c`); study chip-table flags like plane-select and continuous-read hooks. Risk is high behavioral diversity hidden behind one vendor file, including private-state lifecycle and accumulated-vs-last-page ECC semantics.

## `sources/bpf-next/drivers/mtd/nand/spi/macronix.c`
- Purpose/integration: Macronix (`0xC2`) support with vendor op for reading ECCSR, continuous-read toggling, read-retry support, private state `macronix_priv`, and a broad chip table across multi-die and high-density parts.
- Dependencies/risks/study: relies on vendor-op sanity checking in core, `MACRONIX_FEATURE_ADDR_READ_RETRY`, and config bit `MACRONIX_CFG_CONT_READ`; note `write_cache_variants` mix `true` and `false` in program-load macros, so semantics of “random data load” vs full load are worth checking against macro definitions.

## `sources/bpf-next/drivers/mtd/nand/spi/micron.c`
- Purpose/integration: Micron (`0x2c`) support with separate op-variant families, two OOB layouts, die selection via feature register `0xD0`, OTP info/lock helpers for `MT29F2G01ABAGD`, and chip tables for 1G/2G/4G/8G devices.
- Dependencies/risks/study: depends on core target-selection hooks and OTP helper APIs; `micron_spinand_init()` forcibly disables Micron continuous-read feature bits on some series. OTP lock/info paths have the same suspicious `if (!ret) return/goto out` structure seen in ESMT and deserve careful validation.

## `sources/bpf-next/drivers/mtd/nand/spi/otp.c`
- Purpose/integration: generic SPI-NAND OTP support: computes OTP sizes, bounds-checks against vendor-provided layouts, performs raw page-based OTP read/write through `spinand_read_page()`/`spinand_write_page()`, and wires MTD OTP callbacks in `spinand_set_mtd_otp_ops()`.
- Dependencies/risks/study: depends on `spinand->fact_otp` / `user_otp` layout+ops being populated by vendor tables and on `CFG_OTP_ENABLE` toggling; `spinand_otp_rw()` writes through `req.databuf.in` even for writes after casting away const, so request-field conventions are worth confirming from `nand_page_io_req`.

## `sources/bpf-next/drivers/mtd/nand/spi/paragon.c`
- Purpose/integration: Paragon table using manufacturer ID `0xa1`, custom ECC bitmask decode for `PN26G0XA`, unusual OOB free/ecc split, and two chip descriptors `PN26G01A`/`PN26G02A`.
- Dependencies/risks/study: shares manufacturer byte with FMSH, so correct detection depends on deeper ID matching; OOB layout reserves a 4-byte BBM plus extra user bytes and exposes a fifth free section covering bytes `64..127`.

## `sources/bpf-next/drivers/mtd/nand/spi/skyhigh.c`
- Purpose/integration: SkyHigh (`0x01`) support for several S35ML parts, all marked `SPINAND_NO_RAW_ACCESS`, with hidden ECC bytes and a vendor init that primes `REG_BLOCK_LOCK` with `SKYHIGH_CONFIG_PROTECT_EN`.
- Dependencies/risks/study: integration relies on core fallback paths when raw access is unsupported (`isbad`/`markbad` retry with ECC-enabled modes); ECC requirement is unusual (`6` bits per `32` bytes), so upper-layer assumptions about common `512`-byte steps should be checked elsewhere.

## `sources/bpf-next/drivers/mtd/nand/spi/toshiba.c`
- Purpose/integration: Toshiba/Kioxia (`0x98`) support for first- and second-generation serial NANDs, with x4 program-load only on newer parts and bitflip count refinement via feature register `0x30`.
- Dependencies/risks/study: status handling treats both generic `STATUS_ECC_HAS_BITFLIPS` and Toshiba-specific `TOSH_STATUS_ECC_HAS_BITFLIPS_T` as “query extra register”; chip table documents a backward-compat split where first-gen parts lack quad program load.

## `sources/bpf-next/drivers/mtd/nand/spi/winbond.c`
- Purpose/integration: Winbond (`0xEF`) support spanning classic, high-speed, multi-die, and octal/ODTR families; adds vendor ops for VCR writes and target select, HS/VCR configuration callbacks, and multiple OOB/ECC schemes.
- Dependencies/risks/study: deeply tied to core ODTR support, dirmap selection, and vendor ops; key study areas are `w35n0xjw_vcr_cfg()`, `w25n0xjw_hs_cfg()`, and multi-die `w25m02gv_select_target()`. Risks are interface-mode transitions, dummy-cycle programming, and ensuring init forces buffer-read mode across all dies.

## `sources/bpf-next/drivers/mtd/nand/spi/xtx.c`
- Purpose/integration: XTX (`0x0B`) support with two ECC/OOB families (`XT26G0xA` and `XT26xxxD`) and a straightforward chip table covering A/D/Q variants.
- Dependencies/risks/study: ECC decoding uses different bit placements between families and `FIELD_GET()` against `STATUS_ECC_MASK` for D-series; layout assumptions are simple half-OOB or fixed-offset schemes.

## `sources/bpf-next/drivers/mtd/nftlcore.c`
- Purpose/integration: block-translation driver for legacy NAND Flash Translation Layer on DiskOnChip devices; attaches only to NAND MTDs named `"DiskOnChip"`, mounts via `NFTL_mount()`, provides 512-byte sector read/write, OOB helpers, geometry, chain folding, free-block selection, and block translation registration.
- Dependencies/risks/study: depends on `nftlmount.c` routines, raw MTD OOB operations, and `mtd_blktrans`; this is legacy, stateful recovery code with many hand-rolled invariants (`MAX_LOOPS`, chain traversal, fold-in-place/out-of-place). Risk surface is high: silent corruption paths, power-fail recovery, and extensive mutable metadata in OOB.

## `sources/bpf-next/drivers/mtd/nftlmount.c`
- Purpose/integration: NFTL mount/recovery path: locates `ANAND` media headers, allocates `EUNtable`/`ReplUnitTable`, interprets boot records and bad blocks, validates chains, checks fold marks, reformats invalid/unreferenced blocks, and initializes free-block accounting.
- Dependencies/risks/study: depends on NFTL OOB structures and helpers from `nftlcore.c`; recovery policy is conservative and formatting-heavy. Study `find_boot_record()`, `NFTL_formatblock()`, and `NFTL_mount()`; risks include old-style error handling, metadata trust boundaries, and comments acknowledging ambiguity around interrupted folds and power-fail cases.

## `sources/bpf-next/drivers/mtd/parsers/Kconfig`
- Purpose/integration: Kconfig menu for MTD partition parsers, exposing parser-specific dependencies/defaults for OF, cmdline, RedBoot, TRX, BCM, AFS, SMEM, Sercomm, etc.
- Dependencies/risks/study: this is the feature-selection matrix for parser objects in `parsers/Makefile`; several entries select helper symbols (`CRC32`, `MTD_PARSER_IMAGETAG`) or default on architecture-specific configs.

## `sources/bpf-next/drivers/mtd/parsers/Makefile`
- Purpose/integration: maps parser Kconfig symbols to parser objects, including composite `ofpart-y` assembly with optional BCM4908/Linksys pieces.
- Dependencies/risks/study: build wiring is straightforward; note `ofpart` is a multi-object target while most others are single objects.

## `sources/bpf-next/drivers/mtd/parsers/afs.c`
- Purpose/integration: ARM Firmware Suite partition parser registered as `mtd_part_parser "afs"` with OF match `"arm,arm-firmware-suite"`; detects AFS v1/v2 footers per eraseblock, validates checksums, and emits MTD partitions from embedded image metadata.
- Dependencies/risks/study: depends on raw `mtd_read()`, `mtd_partition`, and eraseblock-aligned scanning; study `afs_parse_v1_partition()` vs `afs_parse_v2_partition()` because v2 checksum/padding handling is architecture-sensitive and the v2 loop appears to overwrite one `part` entry per region rather than emit multiple entries, which is a potential behavioral limitation/bug.
