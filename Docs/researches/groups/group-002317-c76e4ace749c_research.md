## `sources/bpf-next/drivers/mmc/host/cqhci-core.c`
- Purpose: core CQHCI (eMMC command queue engine) implementation for MMC hosts, handling descriptor allocation, request submission, IRQ completion, timeout/error recovery, and platform/MMC core registration.
- Important symbols/config: `DCMD_SLOT=31`, `NUM_SLOTS=32`, `struct cqhci_slot`, `cqhci_host_alloc_tdl()`, `__cqhci_enable()/__cqhci_disable()`, `cqhci_request()`, `cqhci_irq()`, `cqhci_recovery_start()/finish()`, `cqhci_cqe_ops`, `cqhci_init()`, `cqhci_pltfm_init()`. Descriptor sizing depends on `CQHCI_TASK_DESC_SZ_128`, `dma64`, and `CQHCI_QUIRK_SHORT_TXFR_DESC_SZ`.
- Dependencies: Linux MMC core (`mmc_host`, `mmc_request`, `mmc_cqe_request_done()`), DMA API, scatterlists, waitqueues/spinlocks, MMIO via `cqhci_readl/writel()`, optional host callbacks in `cq_host->ops`, and crypto helper `cqhci_crypto_*`.
- Integration role: sits between generic MMC CQE callbacks and controller-specific wrappers. Host drivers populate `struct cqhci_host`, possibly override descriptor/register behavior, then expose this engine via `mmc->cqe_ops`.
- Risks: recovery is stateful and lock-sensitive; `qcnt`, `slot[tag].mrq`, `recovery_halt`, and IRQ completion ordering must remain consistent. Descriptor memory is manually sized and split across task/link/transfer regions, so off-by-one or queue-depth mismatches would be serious. Direct-command detection uses `mrq->cmd ? DCMD_SLOT : mrq->tag`, which is unusual and worth checking against caller conventions.
- Study notes: follow the lifecycle `cqhci_init()` -> `cqhci_enable()` -> `cqhci_request()` -> `cqhci_irq()` -> recovery paths. The error model is “mark request(s), halt CQE, clear tasks, complete all outstanding MRQs with synthesized errors”.

## `sources/bpf-next/drivers/mmc/host/cqhci-crypto.c`
- Purpose: optional inline-encryption support for CQHCI, translating blk-crypto requests into CQHCI crypto capability/keyslot programming.
- Important symbols/config: `cqhci_crypto_algs[]` currently maps only `BLK_ENCRYPTION_MODE_AES_256_XTS`; key operations are `cqhci_crypto_keyslot_program()` and `cqhci_crypto_keyslot_evict()`. `cqhci_crypto_init()` reads `CQHCI_CCAP`/`CQHCI_CRYPTOCAP`, initializes `mmc->crypto_profile`, clears all keyslots, and forces 128-bit task descriptors.
- Dependencies: blk-crypto/blk-crypto-profile APIs, `struct cqhci_host` crypto fields from `cqhci.h`, MMIO register access, and MMC host crypto profile plumbing.
- Integration role: extends the generic CQHCI path so `cqhci_core` can set `CQHCI_CRYPTO_GENERAL_ENABLE` and append crypto metadata into 128-bit task descriptors.
- Risks: capability matching is strict on algorithm, key size, and supported data unit mask; unsupported combinations silently clear `MMC_CAP2_CRYPTO` at init. Hardware only advertises 32-bit DUN support here (`max_dun_bytes_supported = 4`), so higher-layer assumptions must match.
- Study notes: the init path has two modes: default profile creation vs `uses_custom_crypto_profile`. Keyslot contents are zeroized with `memzero_explicit()` after programming.

## `sources/bpf-next/drivers/mmc/host/cqhci-crypto.h`
- Purpose: small crypto glue header for CQHCI, with `CONFIG_MMC_CRYPTO` feature gating.
- Important symbols/config: `cqhci_crypto_init()` declaration/stub; inline `cqhci_crypto_prep_task_desc()` that emits descriptor bits 64-127 using `CQHCI_CRYPTO_ENABLE_BIT`, `CQHCI_CRYPTO_KEYSLOT()`, and `bc_dun[0]`.
- Dependencies: `struct mmc_request`, MMC crypto context fields (`mrq->crypto_ctx`, `mrq->crypto_key_slot`), and `cqhci.h` bit definitions.
- Integration role: lets `cqhci-core.c` compile the same descriptor-preparation code regardless of whether MMC crypto is enabled.
- Risks: assumes all DUNs fit in 32 bits and only checks with `WARN_ON_ONCE`; functional correctness depends on `cqhci_crypto_init()` having forced 128-bit task descriptors when crypto is active.
- Study notes: no runtime logic beyond descriptor bit packing; the non-crypto build reduces to no-op helpers.

## `sources/bpf-next/drivers/mmc/host/cqhci.h`
- Purpose: register map, bitfield definitions, crypto layout definitions, host data structures, and inline MMIO accessors for the CQHCI subsystem.
- Important symbols/config: register offsets like `CQHCI_CFG`, `CQHCI_CTL`, `CQHCI_TDLBA`, interrupt bits `CQHCI_IS_*`, descriptor field macros `CQHCI_VALID/END/ACT/...`, crypto capability/config unions, `struct cqhci_host`, and `struct cqhci_host_ops`.
- Dependencies: Linux bitfield helpers, spinlocks/completions/waitqueues, arch I/O helpers, MMC types, and optional `CONFIG_MMC_CRYPTO`.
- Integration role: shared ABI contract between generic CQHCI code and platform-specific users. `struct cqhci_host_ops` is the extension surface for controller quirks and vendor register semantics.
- Risks: descriptor macros directly encode hardware format; any misuse in callers corrupts submission ABI. `struct cqhci_host` mixes runtime state, DMA pointers, and crypto metadata, so partial initialization bugs are plausible.
- Study notes: read this before `cqhci-core.c`; it defines nearly all hardware-facing semantics and the callback model.

## `sources/bpf-next/drivers/mmc/host/davinci_mmc.c`
- Purpose: TI DaVinci MMC/SD/SDIO host driver with mixed PIO/DMA transfer paths, platform-data and DT GPIO support, SDIO IRQ handling, and cpufreq-aware clock retuning.
- Important symbols/config: large register/bitfield block for `DAVINCI_*`; module params `rw_threshold`, `poll_threshold`, `poll_loopcount`, `use_dma`; `struct mmc_davinci_host`; request path `mmc_davinci_request()` -> `mmc_davinci_prepare_data()` -> `mmc_davinci_start_command()`; IRQ handlers `mmc_davinci_irq()` and `mmc_davinci_sdio_irq()`.
- Dependencies: MMC core, DMAengine slave SG, GPIO card-detect/write-protect helpers, clock framework, optional CPUFREQ notifier, platform data `struct davinci_mmc_config`.
- Integration role: standalone legacy MMC host driver, not part of the DW/CQHCI stack. It exposes standard `mmc_host_ops` and handles SoC-specific register protocol directly.
- Risks: dual PIO/DMA path is branchy; FIFO priming, scatterlist iterator use, and timeout/error abort logic are all controller-specific. `calculate_clk_divider()` uses `mmc_pclk` initialized to `0` locally in the open-drain branch, which looks suspicious from the visible code and deserves verification. DMA only works when segment sizes align to `rw_threshold`.
- Study notes: the interrupt handler is the behavioral center. Study version differences (`MMC_CTLR_VERSION_1/2`) and how SDIO interrupt workarounds are applied after data completion.

## `sources/bpf-next/drivers/mmc/host/dw_mmc-bluefield.c`
- Purpose: BlueField-specific extension layer for the Synopsys DW MSHC core.
- Important symbols/config: `dw_mci_bluefield_set_ios()` programs `UHS_REG_EXT` sample/drive fields to fixed values; `dw_mci_bluefield_hw_reset()` uses ARM SMC call `BLUEFIELD_SMC_SET_EMMC_RST_N`; `bluefield_drv_data` plugs these hooks into core DW MMC.
- Dependencies: generic `dw_mmc` and `dw_mmc-pltfm` layers, ARM SMCCC firmware interface, OF match table.
- Integration role: thin SoC adapter registered via `dw_mci_pltfm_register()`, relying on generic DW core for all request/DMA/state-machine behavior.
- Risks: hard-coded sample/drive settings may be board/stepping sensitive; reset depends on secure firmware behavior and only logs `res.a0` failure.
- Study notes: this file is almost entirely policy hooks; real behavior lives in `dw_mmc.c`.

## `sources/bpf-next/drivers/mmc/host/dw_mmc-exynos.c`
- Purpose: Samsung/Exynos/ARTPEC8 specialization for DW MSHC, covering clock/timing programming, HS400 support, tuning, SMU setup, runtime PM quirks, and DT parsing.
- Important symbols/config: `enum dw_mci_exynos_type`, `struct dw_mci_exynos_priv_data`, `dw_mci_exynos_priv_init()`, `dw_mci_exynos_set_ios()`, `dw_mci_exynos_execute_tuning()`, `dw_mci_exynos_prepare_hs400_tuning()`, `dw_mci_exynos_set_data_timeout()` and `dw_mci_exynos_get_drto_clks()` for ARTPEC8.
- Dependencies: core DW MMC hooks (`struct dw_mci_drv_data`), SoC-specific registers/macros from `dw_mmc-exynos.h`, device-tree timing properties, runtime PM, clock framework.
- Integration role: supplies a rich `drv_data` profile consumed by generic DW core. It overrides timing, tuning, timeout encoding, and runtime resume behavior for multiple SoC families.
- Risks: logic branches heavily by `ctrl_type`; wrong compatible or DT timing properties would break sampling/drive setup. Tuning heuristic packs candidates into 8 bits and selects best sample by rotating bitmasks; correctness depends on controller sample semantics.
- Study notes: there are two conceptual clusters: security/HS400 register setup in init/resume paths, and clock-sample tuning. ARTPEC8 shares much of Exynos logic but swaps in extended timeout handling.

## `sources/bpf-next/drivers/mmc/host/dw_mmc-exynos.h`
- Purpose: Exynos-specific register offsets and bitfield helpers for DW MSHC timing, HS400, and SMU/security features.
- Important symbols/config: `SDMMC_CLKSEL/CLKSEL64`, HS400 register offsets, `SDMMC_CLKSEL_*` macros, DQS delay helpers, SMU register offsets and control bits, fixed CIU dividers, and `EXYNOS_CCLKIN_MIN`.
- Dependencies: included only by Exynos extension code; no runtime behavior itself.
- Integration role: defines the hardware ABI used by `dw_mmc-exynos.c`.
- Risks: timing macros directly shape register encodings; any misuse in callers affects clock/sample/drive setup and security region configuration.
- Study notes: the split between `CLKSEL` and `CLKSEL64` is central to how newer SoCs are handled in the C file.

## `sources/bpf-next/drivers/mmc/host/dw_mmc-hi3798cv200.c`
- Purpose: HiSilicon Hi3798CV200 DW MSHC adapter adding clock-phase control and a simple phase-sweep tuning algorithm.
- Important symbols/config: private clocks `sample_clk`/`drive_clk`; `dw_mci_hi3798cv200_set_ios()` toggles DDR/HS400 bits and sets drive phase per timing mode; `dw_mci_hi3798cv200_execute_tuning()` sweeps 8 sample phases and picks midpoint of the valid window.
- Dependencies: generic DW platform registration, clock framework phase APIs, MMC tuning helper `mmc_send_tuning()`.
- Integration role: plugs `init`, `set_ios`, and `execute_tuning` into DW core through `hi3798cv200_data`.
- Risks: tuning assumes a single contiguous valid region over 8 coarse phase points; fragmented windows or unstable hardware could choose suboptimal sample points. Init manually enables clocks and remove manually disables them.
- Study notes: this is a compact example of a SoC file that only customizes timing and tuning, not request flow.

## `sources/bpf-next/drivers/mmc/host/dw_mmc-hi3798mv200.c`
- Purpose: newer HiSilicon variant with DLL-assisted tuning, DT-provided phase map usage, and CRG regmap control.
- Important symbols/config: `struct dw_mci_hi3798mv200_priv`, `dw_mci_hi3798mv200_set_ios()`, DLL toggles via `dw_mci_hi3798mv200_enable_tuning()/disable_tuning()`, and `dw_mci_hi3798mv200_execute_tuning_mix_mode()` which treats `SDMMC_TUNING_FIND_EDGE` as failure and writes tuned phase back into `host->phase_map`.
- Dependencies: generic DW core, clock phase APIs, syscon/regmap phandle `"hisilicon,sap-dll-reg"`, DT phase map populated elsewhere.
- Integration role: similar to the CV200 driver but more integrated with common phase-map infrastructure and external CRG/DLL control.
- Risks: tuning mutates shared `host->phase_map` entries for multiple timing modes, so later mode switches depend on this side effect. DLL enable/disable failures abort tuning directly.
- Study notes: compare with `hi3798cv200`: same midpoint-window idea, but with DLL handshakes and host phase-map updates instead of only programming the sample clock immediately.

## `sources/bpf-next/drivers/mmc/host/dw_mmc-k3.c`
- Purpose: Hisilicon K3-family DW MSHC extensions for Hi4511/Hi6220/Hi3660, mainly clocking, voltage switching, and tuning policy.
- Important symbols/config: `struct k3_priv`, timing table `hs_timing_cfg`, voltage syscon bits `AO_SCTRL_SEL18`/`SDCARD_IO_SEL18`, `dw_mci_hi6220_switch_voltage()`, `dw_mci_hi3660_execute_tuning()`, `dw_mci_hs_set_timing()`, and distinct `drv_data` instances for K3/Hi6220/Hi3660.
- Dependencies: DW core hooks, regmap/syscon, regulator framework, MMC timing enums, clock framework.
- Integration role: multi-SoC adapter layer; common probe matches compat string to the right `drv_data` and delegates to generic `dw_mci_pltfm_register()`.
- Risks: timing setup is table-driven off `host->mmc->index`, so controller numbering matters. `dw_mci_hi6220_execute_tuning()` is a stub returning success, implying no real tuning. Voltage switching depends on optional syscon presence and sometimes skips SDIO controller `DWMMC_SDIO_ID`.
- Study notes: Hi3660 is the most complex subtarget here; it adds custom timing search over 32 phases and programs UHS/GPIO timing registers directly.

## `sources/bpf-next/drivers/mmc/host/dw_mmc-pci.c`
- Purpose: PCI wrapper for Synopsys DW MCI, instantiating the generic core on a PCI device.
- Important symbols/config: fixed vendor/device IDs, `DW_MCI_CAPABILITIES`, and `dw_mci_pci_probe()` which allocates `dw_mci`, maps BAR 2, seeds defaults (`fifo_depth`, `detect_delay_ms`, `bus_hz`), and calls `dw_mci_probe()`.
- Dependencies: PCI core, generic `dw_mmc.c`, runtime PM ops exported as `dw_mci_pmops`.
- Integration role: minimal transport/bus adaptation for the common DW MMC engine.
- Risks: hard-coded `bus_hz = 33 MHz` and `fifo_depth = 32` assume the PCI device matches those defaults. No per-board quirks beyond common caps.
- Study notes: useful as the simplest host instantiation path for the DW core.

## `sources/bpf-next/drivers/mmc/host/dw_mmc-pltfm.c`
- Purpose: common platform-device wrapper for DW MSHC, plus a small SoCFPGA-specific init helper.
- Important symbols/config: `dw_mci_pltfm_register()` allocates the host, gets IRQ and MMIO resource, sets `phy_regs`, stores `drv_data`, then calls `dw_mci_probe()`. `dw_mci_socfpga_priv_init()` writes sysmgr clock-phase settings when `clk-phase-sd-hs` is present.
- Dependencies: platform bus APIs, generic DW core, optional Altera sysmgr regmap, OF match table.
- Integration role: almost every SoC-specific DW driver in this group delegates probing/removal through this file.
- Risks: very thin wrapper, so most failure handling is pushed down to `dw_mci_probe()`. SoCFPGA phase programming quietly degrades if sysmgr lookup fails.
- Study notes: this file defines the standard extension pattern: SoC driver prepares `struct dw_mci_drv_data`, then calls `dw_mci_pltfm_register()`.

## `sources/bpf-next/drivers/mmc/host/dw_mmc-pltfm.h`
- Purpose: public declarations for the DW platform wrapper and shared PM ops.
- Important symbols/config: `dw_mci_pltfm_register()`, `dw_mci_pltfm_remove()`, `dw_mci_pmops`.
- Dependencies: consumers are the various `dw_mmc-*.c` adapter drivers.
- Integration role: narrow interface between SoC wrappers and the shared platform/core implementation.
- Risks: none in this header itself; it is purely declarative.
- Study notes: use alongside `dw_mmc.h` to see what SoC drivers are allowed to override.

## `sources/bpf-next/drivers/mmc/host/dw_mmc-rockchip.c`
- Purpose: Rockchip-specific DW MSHC timing/tuning support, including both external clock-phase clocks and internal phase-register programming.
- Important symbols/config: `struct dw_mci_rockchip_priv_data`, internal timing register helpers `rockchip_mmc_get/set_internal_phase()`, `dw_mci_rk3288_set_ios()`, `dw_mci_rk3288_execute_tuning()`, DT parsers `dw_mci_rk3288_parse_dt()` and `dw_mci_rk3576_parse_dt()`, and runtime PM save/restore of internal phases.
- Dependencies: DW core hooks, clock framework, OF properties like `"rockchip,desired-num-phases"` and `"rockchip,default-sample-phase"`, optional sample/drive clocks.
- Integration role: supplies per-SoC tuning and phase control policy while reusing the generic DW request/DMA engine.
- Risks: tuning is heuristic and skips ahead after failures to save time; that assumes sufficiently wide bad regions. Internal-phase calculation depends on correct parent clocking and fixed delay-element assumptions (`60 ps`), explicitly noted as approximate.
- Study notes: this file has two hardware models: classic RK3288-style external phase clocks and RK3576-style internal programmable phases. Runtime suspend/resume preserves only the latter.

## `sources/bpf-next/drivers/mmc/host/dw_mmc-starfive.c`
- Purpose: StarFive JH7110 adapter adding simple CIU clock-rate handling for DDR modes and sample-phase tuning via `UHS_REG_EXT`.
- Important symbols/config: `dw_mci_starfive_set_ios()`, `dw_mci_starfive_set_sample_phase()`, `dw_mci_starfive_execute_tuning()`, `MAX_DELAY_CHAIN=32`, `STARFIVE_SMPL_PHASE`.
- Dependencies: generic DW platform/core layers, clock framework, MMC tuning helper.
- Integration role: another thin `drv_data` consumer of the shared DW core.
- Risks: tuning only looks for the first continuous valid interval and picks its midpoint; it does not compare multiple windows. `set_ios()` only special-cases DDR timing and otherwise leaves divider handling to the internal controller path.
- Study notes: conceptually similar to other phase-sweep drivers, but using 32 delay-chain steps encoded directly in the controller register.

## `sources/bpf-next/drivers/mmc/host/dw_mmc.c`
- Purpose: main Synopsys DesignWare MMC/SD/SDIO host controller driver, implementing request state machine, IRQ handling, PIO and DMA data paths, runtime PM, debugfs, voltage switch flow, and common host initialization.
- Important symbols/config: request states (`STATE_*` used throughout), host ops `dw_mci_ops`, DMA backends (`dw_mci_idmac_ops`, `dw_mci_edmac_ops`), timers (`cmd11_timer`, `cto_timer`, `dto_timer`), request engine `dw_mci_start_request()`/`dw_mci_work_func()`, IRQ entry `dw_mci_interrupt()`, bus setup `dw_mci_setup_bus()`, and public lifecycle APIs `dw_mci_alloc_host()`, `dw_mci_probe()`, `dw_mci_remove()`, `dw_mci_runtime_suspend()/resume()`.
- Dependencies: MMC core, regulators, runtime PM, DMA mapping + DMAengine, scatter-gather iterators, clocks/resets, OF/property parsing, optional SoC hooks via `struct dw_mci_drv_data`.
- Integration role: foundational engine used by PCI, platform, and all SoC-specific `dw_mmc-*` wrappers in this group. SoC drivers mainly override timing, tuning, voltage, timeout, or init hooks.
- Risks: this is a complex concurrent state machine with IRQ + timers + workqueue + DMA callbacks. Notable fragile areas are command/data completion races, fallback between DMA and PIO, partial-buffer FIFO handling for unaligned transfers, and recovery after errors/timeouts/reset. The driver intentionally uses timer-based “paranoia” around missing IRQs, so debugging must include both hardware and software timeout paths.
- Study notes: best reading order is `dw_mci_probe()` for setup, `dw_mci_request()`/`dw_mci_start_request()` for submission, `dw_mci_interrupt()` for event capture, then `dw_mci_work_func()` for state transitions. The SoC extension surface is `struct dw_mci_drv_data`; most other files in this group only feed that interface.
