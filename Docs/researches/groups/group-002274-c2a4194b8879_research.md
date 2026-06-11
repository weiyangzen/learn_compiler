## `sources/bpf-next/drivers/memory/brcmstb_memc.c`
- Purpose: Broadcom STB DDR self-refresh power-down (SRPD) driver; exposes SRPD timeout and DDR clock frequency via sysfs and disables/re-enables SRPD across suspend/resume.
- Important symbols/config: `struct brcmstb_memc`, `brcmstb_memc_srpd_config()`, `brcmstb_memc_uses_lpddr45()`, per-hardware `srpd_offset` selected from `brcmstb_memc_of_match[]`; sysfs attrs are `frequency` (RO) and `srpd` (RW).
- Dependencies/integration: platform driver with DT `compatible` matching, MMIO via `devm_platform_ioremap_resource()`, `clock-frequency` DT property, simple PM ops.
- Risks/study notes: LPDDR4/5 writes are blocked because tuning is affected; `device_get_match_data()` is assumed non-NULL; `clock-frequency` read ignores failure and may leave `frequency` as 0; `CNTRLR_CONFIG_*_SHIFT` names are misleading because they are compared as field values, not used as shifts.

## `sources/bpf-next/drivers/memory/da8xx-ddrctl.c`
- Purpose: tiny board-specific DDR controller tuning driver for TI da8xx/da850 systems; it writes hardcoded register tweaks at probe time.
- Important symbols/config: knob table `da8xx_ddrctl_knobs[]`, board settings table `da8xx_ddrctl_board_confs[]`, `da8xx_ddrctl_probe()` loop that matches a board by `of_machine_is_compatible()` and applies masked register updates.
- Dependencies/integration: platform driver for `ti,da850-ddr-controller`; depends on global machine compatibility rather than child-node properties; uses one mapped register block.
- Risks/study notes: not a generic framework, intentionally hardcoded; unsupported boards fail probe with `-EINVAL`; setting values are not range-validated against masks beyond the preserve/replace logic.

## `sources/bpf-next/drivers/memory/dfl-emif.c`
- Purpose: Intel DFL EMIF feature driver exposing per-memory-interface init/calibration state and, on revision 0 only, a sysfs-triggered memory clear operation.
- Important symbols/config: `struct dfl_emif`, `struct emif_attr`, `emif_state_show()`, `emif_clear_store()`, dynamic sysfs visibility via `dfl_emif_visible()` using feature revision and capability bitmaps.
- Dependencies/integration: DFL bus driver (`module_dfl_driver`), 64-bit MMIO (`readq/writeq`), poll helper `readq_poll_timeout()`, sysfs `dev_groups`.
- Risks/study notes: clear is write-only and only accepts `"1"`; `EMIF_CTRL_CLEAR_EN` is treated carefully because its field is WO while other bits are RW; revision > 0 hides `_clear` attrs entirely; availability is derived from capability register bitmaps, so bad hardware reporting would directly affect sysfs layout.

## `sources/bpf-next/drivers/memory/emif-asm-offsets.c`
- Purpose: build helper that emits TI EMIF SRAM/assembly offsets by calling `ti_emif_asm_offsets()`.
- Important symbols/config: single `main()` wrapper around the macro/function from `linux/ti-emif-sram.h`.
- Dependencies/integration: not a runtime driver; this is part of build-time ABI generation for low-level PM/assembly code.
- Risks/study notes: any layout changes in SRAM/PM structs must stay synchronized with whatever `ti_emif_asm_offsets()` emits.

## `sources/bpf-next/drivers/memory/emif.c`
- Purpose: main TI EMIF SDRAM controller driver for LPDDR2-class devices; handles controller setup, low-power policy, temperature polling/interrupts, register caching, and debugfs inspection.
- Important symbols/config: `struct emif_data`; globals `emif1`, `device_list`, `emif_lock`; initialization in `emif_onetime_settings()`; DT/platform-data parsing in `of_get_memory_device_details()` and `get_device_details()`; temp handling in `handle_temp_alert()`/`emif_threaded_isr()`.
- Dependencies/integration: relies on `emif.h` register definitions, JEDEC data from `jedec_ddr.h`/`jedec_ddr_data.c`, OF helpers from `of_memory.c`, debugfs, threaded IRQs, and platform PM/reboot APIs.
- Risks/study notes: probe adds the device to `device_list` before later failure points and does not remove it on error; many flows are LPDDR2-specific despite generic naming; custom config and timing fallback behavior is permissive and may silently use JEDEC defaults; DVFS/frequency-update integration is incomplete (`TODO` path in `do_freq_update()`).

## `sources/bpf-next/drivers/memory/emif.h`
- Purpose: shared EMIF register map, bitfield definitions, timing constants, PHY magic values, and core data structures used by the TI EMIF stack.
- Important symbols/config: `EMIF_*` register offsets/masks, low-power defaults, ZQ/temp alert constants, `struct emif_regs`, exported SRAM/PM symbols and function declarations.
- Dependencies/integration: included by `emif.c` and likely by PM/SRAM support code; also supports assembly-side consumers through the `__ASSEMBLY__` guards.
- Risks/study notes: this is effectively an ABI/control-plane header for multiple compilation domains; changing offsets, masks, or `struct emif_regs` layout has cross-file and possibly assembly/SRAM consequences.

## `sources/bpf-next/drivers/memory/fsl-corenet-cf.c`
- Purpose: Freescale/NXP CoreNet coherency fabric error-reporting driver; decodes fabric error capture registers on interrupt and logs critical failures.
- Important symbols/config: `struct ccf_info` distinguishes CCF1 vs CCF2 layouts; `ccf_irq()` parses `errdet`, `cecar`, address, and source ID; T1040-specific behavior is detected via undocumented `CCF_BRR`.
- Dependencies/integration: platform driver with OF match on `fsl,corenet1-cf` / `fsl,corenet2-cf`; big-endian MMIO helpers are used throughout.
- Risks/study notes: logging is rate-limited, so repeated failures may lose detail; T1040 feature detection depends on an undocumented register; interrupt-enable semantics differ between CCF1 and CCF2 and are encoded explicitly in probe/remove.

## `sources/bpf-next/drivers/memory/fsl_ifc.c`
- Purpose: Freescale Integrated Flash Controller parent driver; initializes controller-wide state, exposes helper exports, handles controller/NAND IRQs, and populates child devices.
- Important symbols/config: global exported singleton `fsl_ifc_ctrl_dev`; helper exports `convert_ifc_address()` and `fsl_ifc_find()`; IRQ paths `fsl_ifc_ctrl_irq()` and `fsl_ifc_nand_irq()`; controller init in `fsl_ifc_ctrl_init()`.
- Dependencies/integration: OF-based platform driver; child devices are created with `of_platform_default_populate()`, so NAND/NOR clients depend on this parent probing first.
- Risks/study notes: global singleton design tightly couples all IFC consumers to one controller instance; older non-devm patterns (`of_iomap`, manual `request_irq/free_irq`) increase cleanup complexity; controller IRQ also wakes NAND waiters because NAND events are split across two interrupt sources.

## `sources/bpf-next/drivers/memory/jedec_ddr.h`
- Purpose: JEDEC-oriented shared definitions for DDR/LPDDR types, density encodings, timing structures, mode-register constants, and manufacturer IDs.
- Important symbols/config: density/type/io-width enums, LPDDR2 MR4 temperature codes, `struct lpddr2_addressing`, `struct lpddr2_timings`, `struct lpddr2_min_tck`, LPDDR3 timing/min-tck structures, JEDEC table externs.
- Dependencies/integration: core schema header for `emif.c`, `of_memory.c`, and `jedec_ddr_data.c`.
- Risks/study notes: many drivers convert DT-readable values into these compact encodings manually; incorrect density/io-width conversion will propagate into timing and addressing lookups.

## `sources/bpf-next/drivers/memory/jedec_ddr_data.c`
- Purpose: concrete JEDEC LPDDR2 addressing/timing tables plus a manufacturer-ID-to-string helper.
- Important symbols/config: exported `lpddr2_jedec_addressing_table`, `lpddr2_jedec_timings`, `lpddr2_jedec_min_tck`, and `lpddr2_jedec_manufacturer()`.
- Dependencies/integration: serves as fallback/default data for `emif.c` and `of_memory.c`.
- Risks/study notes: `NUM_DDR_ADDR_TABLE_ENTRIES` is 11 but only 10 explicit LPDDR2 addressing initializers are present, so the last element is zero-filled; callers must avoid assuming complete density coverage beyond the visible JEDEC entries.

## `sources/bpf-next/drivers/memory/jz4780-nemc.c`
- Purpose: Ingenic JZ47xx/JZ4780 external memory/NAND controller parent driver; configures per-bank timings from DT and instantiates child devices.
- Important symbols/config: exported helpers `jz4780_nemc_num_banks()`, `jz4780_nemc_set_type()`, `jz4780_nemc_assert()`; timing conversion helpers; `jz4780_nemc_configure_bank()` parses `ingenic,nemc-*` DT properties.
- Dependencies/integration: platform driver with SoC-specific limits via `struct jz_soc_info`; child devices are created only after bank conflict checks and timing setup.
- Risks/study notes: probe force-clears `NEMC_NFCSR`, which may discard bootloader state; the driver intentionally maps only the first `0x54` bytes so EFUSE can coexist; unsupported bus widths currently hard-fail even though earlier SoCs may support more modes.

## `sources/bpf-next/drivers/memory/mtk-smi.c`
- Purpose: large MediaTek SMI interconnect driver covering both common/sub-common blocks and local arbiters (larbs); configures MMU routing, per-port OSTD throttles, clocks, and runtime PM behavior.
- Important symbols/config: `struct mtk_smi`, `struct mtk_smi_larb`, `struct mtk_smi_common_plat`, `struct mtk_smi_larb_gen`; key flows are `mtk_smi_larb_config_port_gen2_general()`, `mtk_smi_common_resume()`, component bind/unbind, and many SoC-specific `ostd`/`bus_sel` tables.
- Dependencies/integration: platform drivers for `mtk-smi-common` and `mtk-smi-larb`; integrates with IOMMU/component framework, runtime PM, bulk clocks, device links, and optionally secure monitor calls (`arm_smccc_smc`) for secure-world MMU control.
- Risks/study notes: heavy SoC table content means correctness is data-driven and hard to audit locally; some larbs bypass common config entirely via `larb_direct_to_common_mask`; secure port setup can fail at runtime if firmware support is missing; the file is an interconnect glue layer more than a pure memory controller.

## `sources/bpf-next/drivers/memory/mvebu-devbus.c`
- Purpose: Marvell device-bus timing programmer for Orion/Armada external-device buses, then parent-side child population.
- Important symbols/config: `struct devbus`, timing parsers `get_timing_param_ps()` / `devbus_get_timing_params()`, register writers `devbus_orion_set_timing_params()` and `devbus_armada_set_timing_params()`.
- Dependencies/integration: platform driver using DT timing properties, enabled input clock, and `of_platform_populate()` to defer child probing until timing setup is done.
- Risks/study notes: DT properties are treated as mandatory unless `devbus,keep-config` is set; there is little explicit field-width validation before packing values into register bitfields; Orion packing is especially non-obvious because high bits are split into separate extension bits.

## `sources/bpf-next/drivers/memory/of_memory.c`
- Purpose: OpenFirmware parsing helpers for LPDDR2/LPDDR3 timings, min-tck values, and LPDDR2 chip identification.
- Important symbols/config: `of_get_min_tck()`, `of_get_ddr_timings()`, `of_lpddr3_get_min_tck()`, `of_lpddr3_get_ddr_timings()`, `of_lpddr2_get_info()`; helpers aggregate child timing nodes by compatible string.
- Dependencies/integration: uses JEDEC defaults/types from `jedec_ddr.h`; exported for DDR drivers such as `emif.c`.
- Risks/study notes: fallback policy is inconsistent across families (`LPDDR2` often falls back to defaults, `LPDDR3` often returns `NULL`); the `ret |= of_property_read_*()` style only tells “something failed”, not what; manufacturer inference scans `compatible` strings heuristically.

## `sources/bpf-next/drivers/memory/of_memory.h`
- Purpose: public declaration header for the OF DDR helper routines, with stubbed inline fallbacks when `CONFIG_OF` or `CONFIG_DDR` is disabled.
- Important symbols/config: function prototypes for LPDDR2/LPDDR3 timing/min-tck/info parsing; `#if defined(CONFIG_OF) && defined(CONFIG_DDR)` gating.
- Dependencies/integration: included by memory drivers that optionally consume DT-provided timing data.
- Risks/study notes: stub behavior is mostly `NULL`, so callers must supply their own fallback/default handling correctly.

## `sources/bpf-next/drivers/memory/omap-gpmc.c`
- Purpose: TI GPMC core driver covering chip-select allocation, timing computation/programming, child-device DT probing, NAND/OneNAND support hooks, wait-pin GPIO/IRQ exposure, and suspend context save/restore.
- Important symbols/config: global controller state around `gpmc_base`, `gpmc_cs[]`, `gpmc_mem_root`; exported APIs `gpmc_cs_request()`, `gpmc_cs_free()`, `gpmc_cs_set_timings()`, `gpmc_calc_timings()`, `gpmc_omap_get_nand_ops()`, `gpmc_omap_onenand_set_timings()`; DT child path is `gpmc_probe_generic_child()`.
- Dependencies/integration: combines platform driver, DT child population, GPIO chip, IRQ domain, runtime PM, CPU PM notifier, and NAND-specific exported register maps.
- Risks/study notes: `gpmc_cs_set_reserved()` ignores its `reserved` argument and always sets the reserved flag, so `gpmc_cs_free()` does not actually clear reservation state; the timing path mixes ps and ns with compatibility conversions and several `TODO`/legacy comments; the file is highly stateful and globally shared, so ordering and rollback bugs matter.

## `sources/bpf-next/drivers/memory/pl172.c`
- Purpose: AMBA PrimeCell PL172/PL175/PL176 static memory controller configuration driver; programs per-chip-select bus width and timing, then populates children below each configured CS node.
- Important symbols/config: `pl172_timing_prop()` converts DT ns timings into register cycles with hardware-specific start offsets; `pl172_setup_static()` writes `MPMC_STATIC_CFG` and wait registers; supported revisions are decoded from AMBA part/rev.
- Dependencies/integration: AMBA driver with child-node parsing and `of_platform_populate()`; depends on enabled `mpmcclk`.
- Risks/study notes: invalid child nodes are skipped rather than failing the whole probe; timing calculations are constrained by per-register max fields and reject “too tight” settings; only static-chip-select programming is handled here, not dynamic SDRAM control.

## `sources/bpf-next/drivers/memory/pl353-smc.c`
- Purpose: thin AMBA wrapper for the ARM PL353 static memory controller; manages clocks/PM and instantiates exactly one supported child device.
- Important symbols/config: `struct pl353_smc_data`, simple suspend/resume that disables/enables `memclk` and `aclk`, supported child compat list `pl353_smc_supported_children[]`.
- Dependencies/integration: AMBA driver; after clocks are enabled it scans child DT nodes and creates the first matching `cfi-flash` or `arm,pl353-nand-r2p1` device.
- Risks/study notes: only a single child is supported; unsupported children are merely warned about; if no compatible child exists the probe fails even though the controller itself mapped/clocks-enabled successfully.

## `sources/bpf-next/drivers/memory/renesas-rpc-if-regs.h`
- Purpose: register-definition header for the Renesas RPC interface, covering direct-read, serial-manual, PHY, and delay/DDR/octal control registers.
- Important symbols/config: macro families for `RPCIF_CMNCR`, `DR*`, `SM*`, `PHYCNT`, `PHYOFFSET*`, and `PHYINT`; comments annotate register availability and SoC-specific validity for some fields.
- Dependencies/integration: pure ABI/header layer for Renesas RPC interface drivers; no code here, but all downstream register programming depends on these encodings.
- Risks/study notes: many macros assume valid caller inputs (for example `*_DMCYC(v)` expects `v >= 1`); SoC/revision-specific field validity is documented only in comments, so misuse is easy if callers ignore platform differences.
