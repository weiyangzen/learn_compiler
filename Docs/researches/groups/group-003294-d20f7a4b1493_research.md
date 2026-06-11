## `sources/bpf-next/drivers/soc/samsung/exynos5420-pmu.c`
- Purpose/integration: Exynos5420-specific PMU backend; `exynos5420_pmu_config[]` is the suspend-state register script for AFTR/LPA/SLEEP, `exynos5420_list_disable_pmu_reg[]` pre-clears selected local block CMU registers, and `exynos5420_pmu_data` plugs this SoC into the shared Exynos PMU framework.
- Key details/risks: `exynos5420_powerdown_conf()` stores current cluster affinity in `EXYNOS_IROM_DATA2` for correct wake cluster; `exynos5420_pmu_init()` disables L2 retention, masks ATB-related LPI paths, sets ACE/ACP skip-deactivate bits, tunes reset/wakeup spread registers, and enables `EXYNOS5420_USE_STANDBY_WFI_ALL`. Heavy use of raw register writes and magic constants means table drift or wrong register definitions would directly break suspend/resume or cluster wake behavior.

## `sources/bpf-next/drivers/soc/samsung/exynos5422-asv.c`
- Purpose/integration: Implements Exynos5422 Adaptive Supply Voltage setup; huge `asv_arm_table`/`asv_kfc_table` datasets provide frequency-to-voltage bins, `exynos5422_asv_init()` selects the proper table/group from CHIPID/AUX info, then installs an `opp_get_voltage` callback for OPP rewriting.
- Key details/risks: Group selection comes from either signed SG fields or IDS/HPM thresholds in `__asv_limits`; offset-voltage logic sets per-subsystem base/high/low offsets from AUX bits and applies them in `exynos5422_asv_opp_get_voltage()`. Risks include extreme dependence on packaging bitfields and table indexing, plus a visible unit inconsistency in KFC frequency columns (`1500000` vs `1500` style entries across tables) that is worth verifying against the consumer’s expected units.

## `sources/bpf-next/drivers/soc/samsung/exynos5422-asv.h`
- Purpose/integration: Small public header for the Exynos5422 ASV backend; defines subsystem IDs (`ARM`, `KFC`) and exposes `exynos5422_asv_init()` to the common ASV code.
- Key details/risks: Build gating is via `CONFIG_EXYNOS_ASV_ARM`; when disabled, the inline stub returns `-ENOTSUPP`. Study note: this header is purely interface glue, so actual semantics live in `exynos-asv.h` and the `.c` implementation.

## `sources/bpf-next/drivers/soc/samsung/gs101-pmu.c`
- Purpose/integration: GS101/Tensor PMU backend; defines large regmap-readable/writeable ranges for PMU exposure and publishes `gs101_pmu_data` with `pmu_secure`/`pmu_cpuhp` enabled so the shared Exynos PMU layer can use secure accessors.
- Key details/risks: Secure helpers `tensor_sec_reg_write/read/update_bits` marshal PMU writes through SMC `0x82000504`; `tensor_set_bits_atomic()` uses hardware set/clear addressing for PMU_ALIVE registers and `tensor_is_atomic()` exempts a few offsets. Risks are hardware-coupled range tables and the narrow exception list for atomic-vs-RMW decisions, since a wrong choice could race with other PMU masters.

## `sources/bpf-next/drivers/soc/samsung/s3c-pm-check.c`
- Purpose/integration: Suspend/resume RAM integrity checker for Samsung S3C; walks `iomem_resource`, computes CRC32 per `CHECK_CHUNKSIZE`, stores them before suspend, and rechecks them after resume.
- Key details/risks: Core helpers are `s3c_pm_run_res()`, `s3c_pm_countram()`, `s3c_pm_makecheck()`, and `s3c_pm_runcheck()`; it skips the current stack page and the CRC buffer itself during restore verification. Risks are old-style assumptions: direct `phys_to_virt()` access to all RAM, GNU pointer arithmetic on `void *`, and 32-bit-centric stack-page math (`(u32)&calc`), so this is tightly tied to legacy ARM memory layout expectations.

## `sources/bpf-next/drivers/soc/sophgo/Kconfig`
- Purpose/integration: Declares Sophgo SoC driver build options; `SOPHGO_CV1800_RTCSYS` and `SOPHGO_SG2044_TOPSYS` are tristates under `ARCH_SOPHGO || COMPILE_TEST`.
- Key details/risks: Both select `MFD_CORE`, showing these are parent MFD/syscon-style drivers rather than end-function drivers. Study note: help text indicates subdevice expectations (`cv1800-rtcsys`, `sg2044-topsys`) and the Makefile maps these symbols directly to object files.

## `sources/bpf-next/drivers/soc/sophgo/Makefile`
- Purpose/integration: Build glue for Sophgo SoC drivers, mapping Kconfig symbols to `cv1800-rtcsys.o` and `sg2044-topsys.o`.
- Key details/risks: No composite objects or conditional subdirectories; integration is intentionally minimal. Study note: any new Sophgo SoC parent driver would need both a Kconfig entry and a line here.

## `sources/bpf-next/drivers/soc/sophgo/cv1800-rtcsys.c`
- Purpose/integration: Very small MFD parent for the CV1800 RTC subsystem; resolves the named `alarm` IRQ and instantiates one child cell, `"cv1800b-rtc"`.
- Key details/risks: `cv1800_rtcsys_irq_resources[]` is mutated at probe time with the real IRQ, and `devm_mfd_add_devices()` performs the actual child creation. Risk is that this parent adds almost no validation or register handling, so it assumes DT naming/resource layout and child-driver expectations are already correct.

## `sources/bpf-next/drivers/soc/sophgo/sg2044-topsys.c`
- Purpose/integration: MFD/syscon parent for SG2044 TOP system control; probe simply registers one child cell, `"sg2044-pll"`.
- Key details/risks: Dependencies are just core platform/MFD infrastructure and an OF match on `"sophgo,sg2044-top-syscon"`. Study note: this file is deliberately thin; all real clock/control behavior is expected in the child driver, so integration issues will mostly be DT compatibility or missing child support.

## `sources/bpf-next/drivers/soc/sunxi/Kconfig`
- Purpose/integration: Defines two built-in sunXi SoC support switches, `SUNXI_MBUS` and `SUNXI_SRAM`, both defaulting on for `ARCH_SUNXI`.
- Key details/risks: `SUNXI_MBUS` documents DMA-offset fixups for MBUS quirks; `SUNXI_SRAM` selects `REGMAP_MMIO`, signaling that the SRAM controller exposes syscon/regmap-facing registers. Study note: both are `bool`, so these drivers are intended as core SoC plumbing rather than unloadable modules.

## `sources/bpf-next/drivers/soc/sunxi/Makefile`
- Purpose/integration: Build glue for the sunXi SoC support objects `sunxi_mbus.o` and `sunxi_sram.o`.
- Key details/risks: Straight symbol-to-object mapping with no layering beyond Kconfig. Study note: both objects are core platform code, matching the `bool` Kconfig choices.

## `sources/bpf-next/drivers/soc/sunxi/sunxi_mbus.c`
- Purpose/integration: Arch init quirk layer that attaches a platform-bus notifier and fixes DMA offsets for legacy Allwinner devices that DMA over MBUS without proper DT interconnect description.
- Key details/risks: `sunxi_mbus_devices[]` is the compatibility allowlist, `sunxi_mbus_platforms[]` gates the whole feature, and `sunxi_mbus_notifier()` calls `dma_direct_set_offset(dev, PHYS_OFFSET, 0, SZ_4G)` unless the node already has `interconnects`. Risk is compatibility-list maintenance: missing entries silently lose the quirk, while stale entries could override DMA setup on boards that should now rely on DT.

## `sources/bpf-next/drivers/soc/sunxi/sunxi_sram.c`
- Purpose/integration: Allwinner SRAM controller driver plus exported claim/release API; parses DT SRAM section phandles, programs SRAM owner-selection bits, optionally exposes selected registers as syscon/regmap, and publishes debugfs state.
- Key details/risks: Main pieces are descriptor tables built with `SUNXI_SRAM_MAP/DATA`, `sunxi_sram_claim()/release()`, variant-specific regmap accessibility via `sunxi_sramc_variant`, and a singleton controller state (`sram_dev`, `base`, `sram_lock`). Risks include singleton/global design, direct register rewrites based on DT-provided function IDs, and possible debug/ownership confusion because `claimed` is software-only and not synchronized with external firmware or bootloader state.

## `sources/bpf-next/drivers/soc/tegra/Kconfig`
- Purpose/integration: Central Tegra SoC configuration matrix; per-family `ARCH_TEGRA_*_SOC` symbols select the right support blocks, while shared options such as `SOC_TEGRA_PMC`, `SOC_TEGRA_FLOWCTRL`, `SOC_TEGRA_FUSE`, and CBB/voltage-coupler knobs wire in subsystem drivers.
- Key details/risks: This file encodes architecture-specific dependencies and feature fanout, including ARM errata, pinctrl, timers, mailboxes, PMC, and the optional CBB error handler. Study note: it is the top-level contract that determines which of the later files can ever build on each Tegra generation.

## `sources/bpf-next/drivers/soc/tegra/Makefile`
- Purpose/integration: Build map for Tegra SoC support, always pulling `fuse/`, `cbb/`, and `common.o`, and conditionally adding flow controller, PMC, voltage couplers, and Tegra186 ARI support.
- Key details/risks: Symbol layering mirrors Kconfig closely; `obj-y += cbb/` means the CBB subtree is always entered, but that subtree itself filters objects via `CONFIG_SOC_TEGRA_CBB`. Study note: this file shows `pmc.o` exists elsewhere even though it is not part of this subset.

## `sources/bpf-next/drivers/soc/tegra/ari-tegra186.c`
- Purpose/integration: Early Tegra186 panic-time MCA dump helper; registers a panic notifier that uses secure monitor calls to read uncore machine-check banks and print status/address/misc registers.
- Key details/risks: `read_uncore_mca()` issues `SMC_SIP_INVOKE_MCE | MCE_SMC_READ_MCA`, `bank_names[]` labels six banks, and `tegra186_ari_init()` only activates on `"nvidia,tegra186"`. Risk is that this path only runs during panic and assumes the firmware SMC interface is alive and compatible, so failures here reduce diagnosability rather than normal functionality.

## `sources/bpf-next/drivers/soc/tegra/cbb/Makefile`
- Purpose/integration: Build glue for Tegra Control Backbone error handling; always includes the common helper and conditionally adds Tegra194- and Tegra234-family implementations.
- Key details/risks: Guarded by `CONFIG_SOC_TEGRA_CBB`, matching the Kconfig SoC-level enable. Study note: shared abstractions live in `tegra-cbb.o`, while SoC-specific decoding logic is split by generation.

## `sources/bpf-next/drivers/soc/tegra/cbb/tegra-cbb.c`
- Purpose/integration: Common support layer for Tegra CBB drivers; provides formatted printing helpers, debugfs hookup, generic ops dispatch (`stall_enable`, `fault_enable`, `error_clear`, `get_status`), IRQ discovery, and `tegra_cbb_register()`.
- Key details/risks: The abstraction depends on `struct tegra_cbb`/`tegra_cbb_ops` from `<soc/tegra/tegra-cbb.h>`; `tegra_cbb_get_irq()` interprets one IRQ as secure-only and two IRQs as non-secure + secure. Risk is that debugfs is a single static file instance bound to the first registered CBB object, so behavior relies on SoC-specific `debugfs_show()` implementations iterating global state instead of using only `file->private`.

## `sources/bpf-next/drivers/soc/tegra/cbb/tegra194-cbb.c`
- Purpose/integration: Tegra194-generation CBB error decoder; probes multiple NOC types, enables error logging/interrupts, decodes ErrLogger registers into human-readable route/aperture/initiator data, and optionally BUG/WARNs for in-band CCPLEX-originated faults.
- Key details/risks: The file is dominated by SoC data tables (`*_routeid_*`, `*_apert_lookup`) and decode helpers (`*_parse_routeid`, `*_parse_userbits`, `print_errlog*`, `tegra194_cbb_err_isr()`); probe also optionally maps AXI2APB bridges from `nvidia,axi2apb` for finer SLV error diagnostics. Visible risks include extremely table-heavy/manual maintenance, a likely decode bug where `clusternoc_parse_userbits()` fills `axprot` from `CLUSTER_NOC_AXCACHE`, and `print_errlog1_2()` printing `SeqId` from a local zero instead of `info->seqid`.

## `sources/bpf-next/drivers/soc/tegra/cbb/tegra234-cbb.c`
- Purpose/integration: CBB 2.0 error handler for Tegra234/238/241/254/264-style fabrics; it decodes fabric notifier status, identifies the error monitor, reads address/attribute/user-bit logs, performs target lookup for timeouts, and supports both OF and selected ACPI matches.
- Key details/risks: Core mechanisms are fabric descriptors (`struct tegra234_cbb_fabric`), per-SoC fabric/target tables, firewall-based “can Linux write notifier regs?” gating, `tegra234_cbb_mask_serror()`, `print_err_notifier()`, and `tegra234_cbb_isr()`. Risks are high maintenance cost from many hard-coded fabric offsets/IDs, partial monitoring when firewall policy blocks enablement, and strong dependence on firmware/hardware register contracts across several SoC generations.

## `sources/bpf-next/drivers/soc/tegra/common.c`
- Purpose/integration: Shared Tegra SoC helpers; `soc_is_tegra()` identifies classic DT compatibles, and `devm_tegra_core_dev_init_opp_table()` configures device OPP support, including Tegra-specific supported-hw filtering and optional initial OPP state synchronization.
- Key details/risks: Dependencies are clock, runtime PM, OPP core, and `tegra_sku_info` from fuse code; `tegra_core_dev_init_opp_state()` temporarily enables runtime PM so GENPD performance votes cache correctly, then does a dummy `dev_pm_opp_set_rate()`. Study note: only Tegra20/30/114 currently populate `supported_hw`; later SoCs return early, and the nearby comment about “pre-Tegra124” vs “Tegra124+” support is worth re-reading because the wording appears inconsistent with the code path.

## `sources/bpf-next/drivers/soc/tegra/flowctrl.c`
- Purpose/integration: Low-level Tegra flow-controller access layer used for CPU suspend/power-gating control on older Tegra SoCs; exports CSR read/write helpers and suspend enter/exit programming.
- Key details/risks: `flowctrl_offset_*` arrays map per-CPU register offsets, `tegra_flowctrl_init()` early-maps the MMIO block (with a hardcoded 32-bit fallback address), and `flowctrl_cpu_suspend_enter/exit()` program WFI/WFE behavior differently across Tegra20/30/114/124. Risks are fixed-size 4-CPU tables, hardcoded legacy fallback mapping, and delicate chip-specific suspend semantics where a wrong bitmap can hang cores.

## `sources/bpf-next/drivers/soc/tegra/fuse/Makefile`
- Purpose/integration: Build map for Tegra fuse/speedo support; always includes common fuse helpers and APBMISC access, then adds generation-specific fuse/speedo sources based on SoC family.
- Key details/risks: This subtree underpins `tegra_sku_info` and other SoC-identity logic consumed by files like `common.c` and the CBB code. Study note: the presence of shared `fuse-tegra30.o` plus per-family `speedo-*` objects shows a split between generic fuse access and SoC-specific calibration interpretation.
