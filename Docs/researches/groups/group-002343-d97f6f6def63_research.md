## `sources/bpf-next/drivers/mtd/nand/raw/omap_elm.c`
- Purpose: TI OMAP ELM helper/driver that offloads BCH error-location work; it exports `elm_config()` and `elm_decode_bch_error_page()` for NAND/GPMC-side users rather than owning NAND I/O itself.
- Important symbols: `struct elm_info` holds MMIO base, completion, BCH mode, step count, syndrome size, and suspend context; register macros define per-vector syndrome/status/error-location windows; `elm_load_syndrome()`, `elm_start_processing()`, and `elm_error_correction()` implement the decode pipeline.
- Dependencies/integration: depends on `platform_data/elm.h` types like `enum bch_ecc`, `ERROR_VECTOR_MAX`, and `struct elm_errorvec`; bound as a platform driver via `"ti,am3352-elm"` / `"ti,am64-elm"` and runtime-PM enabled during probe.
- Risks/study notes: decode path waits with `wait_for_completion()` and has no timeout; validation allows some `ecc_steps > ERROR_VECTOR_MAX` cases even though many arrays/register loops are clearly sized around `ERROR_VECTOR_MAX`; suspend/restore logic is subtle and `elm_context_restore()` rewrites fragment 6 with only `ELM_SYNDROME_VALID`, which is worth double-checking against hardware semantics.

## `sources/bpf-next/drivers/mtd/nand/raw/orion_nand.c`
- Purpose: small Marvell Orion glue driver that adapts platform/DT wiring into the raw NAND core, mainly command/address strobes and fast buffer reads.
- Important symbols: `struct orion_nand_info` wraps `nand_controller`, `nand_chip`, and optional clock; `orion_nand_cmd_ctrl()` maps `CLE/ALE` onto address offsets; `orion_nand_read_buf()` has an ARM-specific 64-bit load fast path; `orion_nand_attach_chip()` defaults soft ECC to Hamming.
- Dependencies/integration: consumes `struct orion_nand_data` from DT or platform data (`cle`, `ale`, `bank-width`, `chip-delay`, partitions), uses `nand_scan(nc, 1)`, and registers one MTD named `"orion_nand"`.
- Risks/study notes: non-DT path assumes valid platform data and dereferences `board` without a null guard; bus widths above 16 only trigger `WARN()` and are not sanitized; this is legacy `chip->legacy.*` plumbing with only a thin controller layer.

## `sources/bpf-next/drivers/mtd/nand/raw/pasemi_nand.c`
- Purpose: raw NAND driver for the PA Semi on-chip/localbus NAND interface, bridging OF-described flash mapping with a PCI-exposed LPC control register.
- Important symbols: `struct pasemi_ddata` carries `nand_chip`, cached LPC control address, and controller; `pasemi_hwcontrol()` drives CLE/ALE by MMIO offset and flushes posted writes with `eieio()`/`inl()`; `pasemi_device_ready()` reads ready from `LBICTRL_LPCCTL_NR`.
- Dependencies/integration: requires OF resource 0 for data window plus a PCI device `PCI_VENDOR_ID_PASEMI:0xa008` for control, requests an I/O region for `lpcctl`, sets flash BBT usage, defaults ECC engine to software, then `nand_scan()` + `mtd_device_register()`.
- Risks/study notes: this driver has a hidden cross-bus dependency on a PCI function even though probe is a platform device; it uses manual allocation/unmap/release paths instead of devm for several resources; `pasemi_hwcontrol()` sends non-`NAND_CMD_NONE` traffic to ALE when `NAND_CLE` is absent, so caller expectations matter.

## `sources/bpf-next/drivers/mtd/nand/raw/pl35x-nand-controller.c`
- Purpose: full NAND controller driver for ARM PL35X/PL353 SMC, with `exec_op` support, per-chip timing setup, and optional host Hamming ECC read/write paths.
- Important symbols: `struct pl35x_nandc` owns config/data register windows and a chip list; `pl35x_nfc_exec_op()` uses a NAND op parser; `pl35x_nand_read_page_hwecc()` / `write_page_hwecc()` implement the controller-specific ECC_LAST sequencing; `pl35x_nand_attach_chip()` selects soft/on-die/on-host ECC modes and OOB layout.
- Dependencies/integration: pulls config registers from the AMBA parent, data regs from the platform device, uses a `memclk` clock to derive controller timings, scans DT child chips by `reg`, and registers each MTD separately.
- Risks/study notes: timing code encodes empirical hardware quirks directly (`tREA=1`, extra `tRC` cycle in fast SDR modes); `of_clk_get_by_name(..., "memclk")` is acquired in `setup_interface()` and not released in this file; controller is hard-limited to `PL35X_NAND_MAX_CS == 1` even though much of the code is written with generic list/per-chip structure.

## `sources/bpf-next/drivers/mtd/nand/raw/plat_nand.c`
- Purpose: generic platform NAND wrapper that turns board-provided callbacks and partition info into a standard raw NAND device.
- Important symbols: `struct plat_nand_data` stores controller/chip/MMIO base and optional READY GPIO; `plat_nand_probe()` wires `platform_nand_data.ctrl.*` hooks into `chip->legacy.*`; `plat_nand_attach_chip()` supplies default soft-Hamming ECC selection.
- Dependencies/integration: requires `struct platform_nand_data` from platform data even for OF-matched `"gen_nand"` devices, optionally overrides `dev_ready` with a `"ready"` GPIO, and uses `mtd_device_parse_register()` with platform-provided partition probe types.
- Risks/study notes: this is almost entirely policy-free glue, so correctness depends on external callback implementations; OF matching does not replace the need for platform data; bad/missing callback combinations can only fail late during scan/use.

## `sources/bpf-next/drivers/mtd/nand/raw/qcom_nandc.c`
- Purpose: Qualcomm NAND/QPIC controller driver with heavy DMA/BAM programming, custom `exec_op` support, host ECC/raw page paths, and special handling for boot partitions whose spare bytes are not ECC-protected.
- Important symbols: `struct qcom_nand_host` holds per-chip geometry/config and ECC state; `update_rw_regs()`, `config_nand_*()` and BAM/ADM helpers prepare descriptor-driven transfers; `qcom_nand_attach_chip()` derives codeword layout/ECC mode; `qcom_nandc_codeword_fixup()` switches 516-byte vs 512-byte data layout based on `qcom,boot-partitions`.
- Dependencies/integration: depends on `nand-qpic-common.h` controller infrastructure and SoC property tables, requires clocks and DMA resource mapping, scans DT child chips, and registers partitions via `cmdlinepart`, `ofpart`, or `qcomsmem`.
- Risks/study notes: layout correctness is tightly coupled to controller-specific codeword rules and manual bad-block handling; boot-partition lookup assumes a sensible `qcom,boot-partitions` array ordering but does not sort/normalize it; several flows are stateful (`host->use_ecc`, `nandc->exec_opwrite`, dynamic BAM transaction sizing), so call ordering matters.

## `sources/bpf-next/drivers/mtd/nand/raw/r852.c`
- Purpose: PCI driver for Ricoh 85xx xD/SmartMedia readers, exposing inserted media as NAND/MTD and optionally using a two-stage DMA engine plus onboard ECC.
- Important symbols: DMA path is split across `r852_do_dma()`, `r852_dma_enable()`, `r852_dma_done()`, and IRQ-driven stage transitions; card lifecycle is managed by `r852_card_detect_work()`; ECC hooks are `r852_ecc_hwctl()`, `r852_ecc_calculate()`, and `r852_ecc_correct()`.
- Dependencies/integration: uses `r852.h` register/state definitions plus `sm_common.h`; probe allocates a standalone `nand_chip`, PCI MMIO, coherent bounce buffer, IRQ, and workqueue, but only registers the MTD device when media is actually present.
- Risks/study notes: hotplug instability is handled by suppressing I/O or returning zeroed data when `card_unstable` is set; DMA setup reads 32-bit registers into `uint8_t` temporaries in a few places, which is a visible truncation hazard; many comments mark behavior as guessed or hardware-specific, so this file is partly reverse-engineered.

## `sources/bpf-next/drivers/mtd/nand/raw/r852.h`
- Purpose: private hardware/software contract for the Ricoh driver: MMIO register map, IRQ/DMA/ECC bit definitions, DMA constants, and `struct r852_device`.
- Important symbols: register macros for `R852_CTL`, card status/IRQ, DMA registers, ECC syndrome flags, and `R852_DMA_LEN`; `struct r852_device` tracks MMIO, DMA buffers/state, hotplug workqueue, IRQ state, and cached control register bits.
- Dependencies/integration: included by `r852.c`; also pulls in PCI, completion, workqueue, spinlock, and raw NAND types needed by the driver-private state.
- Risks/study notes: comments explicitly note “unknown”, “probably”, and guessed semantics for multiple bits, so this header documents inferred hardware behavior rather than a firm published spec; the cached `ctlreg` and multi-field DMA state machine are central to understanding the C file.

## `sources/bpf-next/drivers/mtd/nand/raw/renesas-nand-controller.c`
- Purpose: Renesas/Evatronix NAND controller driver for R-Car Gen3 and RZ/N1 variants, supporting generic op execution plus optional host ECC with DMA or FIFO-based subpage access.
- Important symbols: `struct rnandc` owns regs, controller, DMA buffer, IRQ/polling completion, and chip list; `rnandc_exec_op()` directly assembles controller command/address/data sequences; `rnandc_hw_ecc_controller_init()` and the `read/write_*_hw_ecc()` functions implement page/subpage ECC I/O.
- Dependencies/integration: runtime-PM is required at probe; IRQ is optional with polling fallback; child NAND chips are discovered from DT `reg` arrays and can expose multiple chip selects per logical chip; timing setup derives register values from the external `eclk`.
- Risks/study notes: `rnandc_exec_op()` tracks phase ordering manually and declares a `delays` counter that never changes, so “more than one wait delay” validation is effectively dead; ECC correction reporting is approximate because the controller exposes page-level counts, not per-chunk details; BBT-in-OOB is deliberately disabled when flash BBTs are used because OOB bytes are not protected.

## `sources/bpf-next/drivers/mtd/nand/raw/rockchip-nand-controller.c`
- Purpose: Rockchip NAND controller driver with versioned controller configs, DMA-based host BCH ECC, raw/`exec_op` support, and special boot-ROM OOB remapping for boot media.
- Important symbols: `struct nfc_cfg` captures SoC register layout and ECC status decoding; `rk_nfc_select_chip()` switches CE/timing/ECC per target; `rk_nfc_write_page_hwecc()` / `read_page_hwecc()` implement DMA transfers and boot-block ECC swapping; `rk_nfc_ooblayout_*()` exposes the MTD-visible metadata/ECC split.
- Dependencies/integration: bound by compatible-specific `nfc_cfg` tables (`px30`, `rk2928`, `rv1108`), requires `ahb` clock and optionally `nfc` clock plus IRQ, scans DT child chips with mandatory labels, and defaults chips to host-ECC mode.
- Risks/study notes: the boot-ROM layout remaps the first 4 OOB bytes, so physical spare layout and `chip->oob_poi` are intentionally different; `rk_nfc_write_page_raw()` prepares `nfc->page_buf` when `buf == NULL` but then writes from `buf`, which is a clear visible bug-risk; ECC failures mostly surface through `mtd->ecc_stats.failed` while the read path can still return success, so callers must respect stats rather than return value alone.
