## `sources/bpf-next/drivers/soc/fsl/qe/qmc.c`
- Purpose: main CPM1/QE QMC platform driver plus exported per-channel API for timeslot assignment, parameter programming, DMA BD submission/completion, start/stop/reset, and DT/phandle lookup.
- Important symbols/config: dense register/bitfield map for SCC/UCC/QMC PRAM; `struct qmc`, `struct qmc_chan`, `struct qmc_data`; descriptor rings fixed at `QMC_NB_TXBDS`/`QMC_NB_RXBDS` = 8; mode split between `QMC_HDLC` and `QMC_TRANSPARENT`; version split via `qmc_is_qe()` and `qmc_data_{cpm1,qe}`.
- Dependencies/integration: depends on TSA (`tsa_serial_*`) for slot topology and serial connection, CPM/QE command paths (`cpm_command`, `qe_issue_cmd`), DMA-coherent BD/interrupt tables, and DT child nodes describing channel ids and masks. Probe allocates PRAM/DPRAM resources, initializes TSA tables, SCC/UCC state, interrupt rings, then populates child devices.
- Risks/study notes: locking is split across `ts_lock`, `tx_lock`, `rx_lock`; API correctness depends on callers stopping directions before changing TS masks. `qmc_chan_stop/start()` take `ts_lock` and call helpers that take tx/rx locks, so lock ordering matters. `qmc_chan_put()` uses `put_device(chan->qmc->dev)`, but the getters shown do not obviously increment a refcount before returning, so lifetime handling deserves a closer audit. Error cleanup in probe/remove uses `qmc_setbits32(..., 0)` where a clear helper would read more naturally.

## `sources/bpf-next/drivers/soc/fsl/qe/tsa.c`
- Purpose: TSA routing driver that parses DT TDM topology, programs SI RAM route tables and SI mode/global mode registers, manages clocks, and exports TSA serial handles for consumers like QMC.
- Important symbols/config: `struct tsa`, `struct tsa_tdm`, `struct tsa_serial_info`; CPM1/QE dual layouts for SI RAM entries and SIMODE/SIGMR/SIGLMRH; route parsing from `fsl,rx-ts-routes` and `fsl,tx-ts-routes`; serial metadata accumulates frame-sync rate, bit rate, and slot counts.
- Dependencies/integration: integrates with DT bindings for CPM1/QE serial IDs, clock framework, QE UCC mux helper `ucc_set_qe_mux_tsa()`, and consumer APIs in `tsa.h`. Probe initializes SI RAM, parses TDM children, enables clocks, then programs hardware.
- Risks/study notes: cleanup paths look suspicious: in both error unwind and `tsa_remove()`, `l1tsync_clk` cleanup disables/puts `l1rsync_clk`, and `l1tclk_clk` cleanup disables/puts `l1rclk_clk`, likely a copy/paste bug causing leaks and wrong clock shutdown. Route parsing increments `nb_{rx,tx}_ts` cumulatively; duplicated serial IDs across TDMs are supported only insofar as hardware/consumer expectations allow.

## `sources/bpf-next/drivers/soc/fsl/qe/tsa.h`
- Purpose: small consumer-facing interface for TSA serial discovery, connection control, info queries, and QE serial-number lookup.
- Important symbols/config: opaque `struct tsa_serial`; `struct tsa_serial_info` with frame-sync rates, bit rates, and slot counts; exported helpers `tsa_serial_get_byphandle()`, `tsa_serial_connect()`, `tsa_serial_get_info()`, `tsa_serial_get_num()`.
- Dependencies/integration: intended for in-kernel clients such as QMC/UCC-adjacent drivers; no private layout is exposed.
- Risks/study notes: header exposes only read-only info and connection primitives, so all policy remains in `tsa.c`; consumers must respect returned slot-count limits when programming downstream tables.

## `sources/bpf-next/drivers/soc/fsl/qe/ucc.c`
- Purpose: shared QE UCC mux/clock routing helpers for management, Rx/Tx clock source selection, grant/breakpoint muxing, and TDM clock/sync routing.
- Important symbols/config: `ucc_set_qe_mux_mii_mng()`, `ucc_set_type()`, `ucc_set_qe_mux_rxtx()`, `ucc_set_tdm_rxtx_clk()`, `ucc_set_tdm_rxtx_sync()`; large switch tables encode valid clock-source combinations per UCC/TDM.
- Dependencies/integration: works directly on global QE IMMR mux registers (`qe_immr->qmx`) and uses shared lock `cmxgcr_lock`; consumed by UCC slow/fast and TSA code.
- Risks/study notes: validity is table-driven by hardcoded switch statements, so unsupported pairings fail with `-ENOENT`/`-EINVAL`; this file is pure low-level plumbing and assumes callers already know whether a port is in TSA or NMSI mode.

## `sources/bpf-next/drivers/soc/fsl/qe/ucc_fast.c`
- Purpose: QE UCC-fast initialization/teardown and simple runtime helpers for enabling/disabling Tx/Rx, TOD transmit, and register dumping.
- Important symbols/config: `ucc_fast_init()`, `ucc_fast_free()`, `ucc_fast_enable()`, `ucc_fast_disable()`, `ucc_fast_get_qe_cr_subblock()`; validates FIFO sizing/alignment and programs GUMR plus FIFO/MURAM offsets.
- Dependencies/integration: uses QE MURAM allocators, UCC mux helpers from `ucc.c`, direct `ioremap()` of UCC registers, and optional compile-time hooks like `CONFIG_UGETH_TX_ON_DEMAND`.
- Risks/study notes: old-style API with manual resource handling; errors unwind through `ucc_fast_free()`. It assumes caller-provided `struct ucc_fast_info` is coherent, especially clock/TSA parameters and interrupt masks.

## `sources/bpf-next/drivers/soc/fsl/qe/ucc_slow.c`
- Purpose: QE UCC-slow initialization/teardown and basic Tx control helpers for slow protocols.
- Important symbols/config: `ucc_slow_init()`, `ucc_slow_free()`, `ucc_slow_{enable,disable,stop_tx,restart_tx,graceful_stop_tx}()`, `ucc_slow_get_qe_cr_subblock()`; allocates PRAM and BD rings in MURAM and programs GUMR/function-code/base registers.
- Dependencies/integration: relies on QE command interface, MURAM allocators, and UCC mux helpers. Caller supplies protocol-specific `struct ucc_slow_info`.
- Risks/study notes: only NMSI clock muxing is handled here when `!us_info->tsa`; TSA-specific routing is elsewhere. Error handling is conventional but this remains a legacy low-level API with many caller obligations.

## `sources/bpf-next/drivers/soc/fsl/qe/usb.c`
- Purpose: tiny helper to select QE USB clock source and optionally program a BRG rate.
- Important symbols/config: `qe_usb_clock_set()` maps a subset of `enum qe_clock` values onto `QE_CMXGCR_USBCS*` selectors.
- Dependencies/integration: touches QE mux register `cmxgcr`, uses `cmxgcr_lock`, and calls `qe_setbrg()` for BRG-backed inputs.
- Risks/study notes: API is intentionally narrow; unsupported clocks return `-EINVAL`. The function does not validate the requested `rate` beyond forwarding it to BRG setup.

## `sources/bpf-next/drivers/soc/fsl/rcpm.c`
- Purpose: QorIQ RCPM PM helper that aggregates wakeup-source bitmasks into IPPDEXPCR registers during suspend preparation.
- Important symbols/config: `struct rcpm`, `rcpm_pm_prepare()`, `#fsl,rcpm-wakeup-cells`, optional `little-endian` property, and LS1021A erratum helper `copy_ippdexpcr1_setting()`.
- Dependencies/integration: walks global wakeup sources, reads per-device firmware property `fsl,rcpm-wakeup`, and writes the mapped RCPM register window during `.prepare`.
- Risks/study notes: behavior depends on wakeup sources being attached to parent devices carrying the property. ACPI mode assumes a single RCPM controller. The LS1021A workaround writes SCFG spare state because `IPPDEXPCR1` cannot be read back.

## `sources/bpf-next/drivers/soc/fujitsu/Kconfig`
- Purpose: Kconfig entry for the Fujitsu A64FX diagnostic interrupt driver.
- Important symbols/config: `CONFIG_A64FX_DIAG`, gated by `ARM64` and `ACPI`.
- Dependencies/integration: enables the single driver object built in this directory.
- Risks/study notes: the help text makes clear this is operational/debug support and not a generic platform library.

## `sources/bpf-next/drivers/soc/fujitsu/Makefile`
- Purpose: build glue for the Fujitsu SoC subtree.
- Important symbols/config: `obj-$(CONFIG_A64FX_DIAG) += a64fx-diag.o`.
- Dependencies/integration: direct mapping from Kconfig symbol to one driver object.
- Risks/study notes: none beyond standard Kbuild wiring.

## `sources/bpf-next/drivers/soc/fujitsu/a64fx-diag.c`
- Purpose: ACPI platform driver that enables a BMC-triggered diagnostic interrupt on A64FX and converts it into an immediate panic/NMI panic.
- Important symbols/config: `struct a64fx_diag_priv`; handlers `a64fx_diag_handler_nmi()` and `a64fx_diag_handler_irq()`; MMSC offsets `BMC_DIAG_INTERRUPT_ENABLE/STATUS`; tries `request_nmi()` first, then falls back to `request_irq()`.
- Dependencies/integration: ACPI match `FUJI2007`, MMIO resource 0, IRQ index 1, and Linux IRQ/NMI APIs.
- Risks/study notes: intentionally fatal behavior on interrupt receipt. The fallback to regular IRQ keeps the same panic semantics. Clear/enable/disable helpers do read-modify-write on the BMC diagnostic registers.

## `sources/bpf-next/drivers/soc/gemini/Makefile`
- Purpose: build rule for Gemini SoC init code.
- Important symbols/config: unconditional `obj-y += soc-gemini.o`.
- Dependencies/integration: compiled into the tree rather than optional module logic here.
- Risks/study notes: this file assumes the architecture-side build already scopes inclusion appropriately.

## `sources/bpf-next/drivers/soc/gemini/soc-gemini.c`
- Purpose: early Gemini SoC init hook that sets default bus arbitration policy via syscon.
- Important symbols/config: `gemini_soc_init()` as `subsys_initcall`; programs `GEMINI_GLOBAL_ARB1_CTRL` with burst size `0x20` and GMAC0/1 priority bits.
- Dependencies/integration: guarded by `of_machine_is_compatible("cortina,gemini")`; uses syscon/regmap lookup on `cortina,gemini-syscon`.
- Risks/study notes: simple one-shot tuning code with no teardown. It only updates selected burst/priority fields, so other bits are preserved.

## `sources/bpf-next/drivers/soc/hisilicon/Kconfig`
- Purpose: Kconfig for Kunpeng HCCS support.
- Important symbols/config: `CONFIG_KUNPENG_HCCS`, depends on `ACPI`, `PCC`, and `ARM64 || COMPILE_TEST`.
- Dependencies/integration: exposes sysfs/firmware-driven health and power-management support for HCCS.
- Risks/study notes: explicitly firmware/PCC-dependent; not useful on DT-only systems.

## `sources/bpf-next/drivers/soc/hisilicon/Makefile`
- Purpose: build rule for Kunpeng HCCS.
- Important symbols/config: `obj-$(CONFIG_KUNPENG_HCCS) += kunpeng_hccs.o`.
- Dependencies/integration: standard single-object mapping.
- Risks/study notes: none.

## `sources/bpf-next/drivers/soc/hisilicon/kunpeng_hccs.c`
- Purpose: large ACPI/PCC management driver for Kunpeng HCCS topology discovery, live link/CRC queries, and optional lane power-management controls exposed via sysfs/kobjects.
- Important symbols/config: PCC transport stack around `hccs_pcc_cmd_send()` and version-specific behavior in `hisi04b1_verspec_data` vs `hisi04b2_verspec_data`; topology discovery via `hccs_get_hw_info()`; sysfs trees per chip/die/port; PM control through `dec_lane_of_type`/`inc_lane_of_type`.
- Dependencies/integration: depends on ACPI `_CRS` generic-register resources to obtain PCC channel id, PCC mailbox transport, firmware command protocol described in `kunpeng_hccs.h`, and kobject-based sysfs directories rooted under the device.
- Risks/study notes: concurrency is serialized with `hdev->lock` around firmware commands. Firmware protocol handling validates response lengths and `next_id` progression, which is critical because multi-BD enumeration loops can otherwise spin forever. The sysfs topology is manually managed with many failure paths; study the create/remove symmetry if extending it.

## `sources/bpf-next/drivers/soc/hisilicon/kunpeng_hccs.h`
- Purpose: protocol/data-model header for the Kunpeng HCCS driver.
- Important symbols/config: topology structs `hccs_dev/chip_info/die_info/port_info`; PCC request/response descriptors (`hccs_req_desc`, `hccs_rsp_desc`, `hccs_desc`); firmware subcommands and lane-PM operation constants.
- Dependencies/integration: shared only with `kunpeng_hccs.c` in this subset, but it defines the ABI contract with firmware and the sysfs-facing topology objects.
- Risks/study notes: many structure sizes are constrained by `HCCS_PCC_SHARE_MEM_BYTES = 64`; comments note that actual payload space depends on PCC header format, which explains the version-specific shared-memory fill/copy logic in the C file.

## `sources/bpf-next/drivers/soc/imx/Kconfig`
- Purpose: Kconfig for i.MX SoC information/support drivers.
- Important symbols/config: `CONFIG_SOC_IMX8M` and `CONFIG_SOC_IMX9`; both select `SOC_BUS`, and i.MX8M may also select `ARM_GIC_V3` in one ARMv7 case.
- Dependencies/integration: these options build SoC-identification/platform-helper code rather than broad peripheral support.
- Risks/study notes: defaults favor native ARM64 MXC builds.

## `sources/bpf-next/drivers/soc/imx/Makefile`
- Purpose: build rules for i.MX SoC drivers.
- Important symbols/config: legacy `soc-imx.o` only on `CONFIG_ARM`; `soc-imx8m.o`; `imx93-src.o soc-imx9.o`.
- Dependencies/integration: mixes initcall-only SoC registration with one tiny platform-population helper.
- Risks/study notes: `soc-imx.o` is excluded from ARM64-only builds by the `ifeq ($(CONFIG_ARM),y)` gate.

## `sources/bpf-next/drivers/soc/imx/imx93-src.c`
- Purpose: minimal platform driver that just populates children under an `fsl,imx93-src` node.
- Important symbols/config: `imx93_src_probe()` returns `devm_of_platform_populate(&pdev->dev)`.
- Dependencies/integration: pure DT bus/container node helper.
- Risks/study notes: no resource handling or custom remove path; all behavior lives in child nodes.

## `sources/bpf-next/drivers/soc/imx/soc-imx.c`
- Purpose: generic older i.MX/Vybrid SoC registration path that creates a `soc_device` with family/model/revision/UID.
- Important symbols/config: `imx_soc_device_init()` runs at `device_initcall`; big switch over `__mxc_cpu_type`; UID extraction paths for IIM, OCOTP, and ULP variants; uses `imx_get_soc_revision()`.
- Dependencies/integration: depends on architecture globals from `soc/imx/cpu.h`, DT root `model`, and syscon regmaps for fuse blocks.
- Risks/study notes: error handling is manual rather than devm-based because this is early init code, and failures after registration do not unregister because registration is terminal-success only. The file only covers CPUs represented in the switch; unknown types fall back to `"Unknown"`.

## `sources/bpf-next/drivers/soc/imx/soc-imx8m.c`
- Purpose: i.MX8M-family SoC identification driver that reads OCOTP/anatop/ATF data, registers a `soc_device`, and optionally spawns an `imx-cpufreq-dt` platform device.
- Important symbols/config: per-SoC descriptor `struct imx8_soc_data`; revision helpers `imx8mq_soc_revision()`, `imx8mm_soc_revision()`; UID helpers including 128-bit handling for i.MX8MP; init path `imx8_soc_init()` only on matching machine compatibles.
- Dependencies/integration: uses DT machine matching, platform self-registration, OCOTP clock enable/disable, SMCCC SIP call `IMX_SIP_GET_SOC_INFO`, and `soc_device_register()`.
- Risks/study notes: `imx8mp_soc_uid()` writes two 64-bit values through a `u64 *` parameter even though the callback type looks like `u64 *socuid`; call sites pass a two-element array, so it works locally but is an unusual API shape. Resource prep/unprep is explicit and must stay paired on all error paths.

## `sources/bpf-next/drivers/soc/imx/soc-imx9.c`
- Purpose: i.MX9-family SoC registration driver that obtains SoC id, revision, and 128-bit UID from an SMC call.
- Important symbols/config: `IMX_SIP_GET_SOC_INFO`, macros `SOC_ID`, `SOC_REV_MAJOR`, `SOC_REV_MINOR`, and init path `imx9_soc_init()` that self-registers a platform device/driver pair on matching DT machines.
- Dependencies/integration: relies on ARM SMCCC and DT machine matching for `fsl,imx93/imx94/imx95/imx952`.
- Risks/study notes: success depends entirely on firmware implementing the SIP call and returning `SMCCC_RET_SUCCESS`; there is no fallback fuse-read path.

## `sources/bpf-next/drivers/soc/ixp4xx/Kconfig`
- Purpose: Kconfig for IXP4xx Queue Manager and NPE support.
- Important symbols/config: `CONFIG_IXP4XX_QMGR` and `CONFIG_IXP4XX_NPE`; NPE selects `FW_LOADER` and `MFD_SYSCON`.
- Dependencies/integration: intended as infrastructure selected by Ethernet/HSS drivers.
- Risks/study notes: both drivers are architecture-specific but COMPILE_TEST-capable through the outer condition.

## `sources/bpf-next/drivers/soc/ixp4xx/Makefile`
- Purpose: build rules for IXP4xx queue manager and NPE.
- Important symbols/config: `ixp4xx-qmgr.o`, `ixp4xx-npe.o`.
- Dependencies/integration: straightforward Kconfig-to-object mapping.
- Risks/study notes: none.

## `sources/bpf-next/drivers/soc/ixp4xx/ixp4xx-npe.c`
- Purpose: IXP4xx Network Processor Engine core driver handling reset, firmware loading, mailbox messaging, and module-style accessors for NPE clients.
- Important symbols/config: global `npe_tab[NPE_COUNT]`; low-level command helpers `npe_cmd_{read,write}`; reset sequence `npe_reset()`; firmware parser `npe_load_firmware()` for block-based images with `FW_MAGIC`; exported messaging API `npe_send_message()/npe_recv_message()`.
- Dependencies/integration: maps NPE register banks from platform resources, reads reset capability via syscon/regmap CPU feature bits, uses request_firmware for named blobs `NPE-A/B/C`, and populates OF children when present.
- Risks/study notes: reset/firmware logic is tightly hardware-specific and timing-sensitive, with polling loops and debug-context instruction injection. The global `npe_tab` model assumes a single system-wide instance set. Firmware parsing includes endian-swap support and device/NPE ID checks before writing instruction/data memories.

## `sources/bpf-next/drivers/soc/ixp4xx/ixp4xx-qmgr.c`
- Purpose: IXP4xx Queue Manager core driver exposing queue put/get/status APIs, SRAM-backed queue allocation, and interrupt dispatch.
- Important symbols/config: global MMIO base `qmgr_regs`; queue stats helpers such as `qmgr_stat_empty()`; queue allocation via `__qmgr_request_queue()` and bitmap-managed `used_sram_bitmap`; two interrupt strategies including A0-specific handlers.
- Dependencies/integration: platform resources provide one MMIO region and two IRQs; exported APIs are consumed by higher-level IXP4xx drivers.
- Risks/study notes: driver is effectively singleton/global state. Queue allocation scans a 128-page SRAM bitmap and reserves first four pages for config. IRQ handler arrays are raw function pointers with no refcounting beyond module get/put in queue request/release, so caller teardown ordering matters.

## `sources/bpf-next/drivers/soc/lantiq/Makefile`
- Purpose: build rule for the Lantiq FPI bus driver.
- Important symbols/config: unconditional `obj-y += fpi-bus.o`.
- Dependencies/integration: always built with this subtree.
- Risks/study notes: none.

## `sources/bpf-next/drivers/soc/lantiq/fpi-bus.c`
- Purpose: DT platform driver that configures Lantiq XRX200 FPI/RCU bus settings, disables FPI burst, and populates child devices.
- Important symbols/config: `ltq_fpi_probe()`, `XBAR_ALWAYS_LAST`, `XBAR_FPI_BURST_EN`, `RCU_VR9_BE_AHB1S`, required property `lantiq,offset-endianness`.
- Dependencies/integration: MMIO resource 0 for XBAR, optional phandle lookup named `lantiq,rcu` via syscon/regmap, and DT child population.
- Risks/study notes: comment says RCU configuration is optional, but the current code treats phandle lookup failure as fatal. The function sets AHB endianness before disabling burst and creating child devices.

## `sources/bpf-next/drivers/soc/litex/Kconfig`
- Purpose: Kconfig for LiteX SoC support and its controller driver.
- Important symbols/config: hidden base symbol `LITEX`; user-facing `CONFIG_LITEX_SOC_CONTROLLER` depends on `OF` and `HAS_IOMEM` and selects `LITEX`.
- Dependencies/integration: establishes that other LiteX users should depend on `LITEX`.
- Risks/study notes: help text explicitly treats the controller driver as the common CSR-access anchor.

## `sources/bpf-next/drivers/soc/litex/Makefile`
- Purpose: build rule for LiteX SoC controller support.
- Important symbols/config: `obj-$(CONFIG_LITEX_SOC_CONTROLLER) += litex_soc_ctrl.o`.
- Dependencies/integration: standard Kbuild mapping.
- Risks/study notes: none.

## `sources/bpf-next/drivers/soc/litex/litex_soc_ctrl.c`
- Purpose: LiteX SoC controller driver that validates CSR read/write behavior using a scratch register and registers a restart handler that writes the reset CSR.
- Important symbols/config: `litex_check_csr_access()`, constants for reset/scratch offsets and expected values, `litex_reset_handler()`, OF match `litex,soc-controller`.
- Dependencies/integration: uses the generic LiteX accessors from `linux/litex.h`, a single MMIO resource, and `devm_register_restart_handler()`.
- Risks/study notes: CSR mismatch triggers `panic()`, reflecting the assumption that endianness/CSR wiring problems make the system fundamentally unusable. Restart callback writes reset then returns `NOTIFY_DONE`, so actual restart semantics depend on platform behavior after the write.

## `sources/bpf-next/drivers/soc/loongson/Kconfig`
- Purpose: Kconfig for Loongson-2 GUTS and PM controller support.
- Important symbols/config: `CONFIG_LOONGSON2_GUTS` selects `SOC_BUS`; `CONFIG_LOONGSON2_PM` depends on `LOONGARCH && OF` and built-in input support.
- Dependencies/integration: GUTS is a SoC identification block; PM covers DTS-based suspend/power button support.
- Risks/study notes: PM is `bool`, not module-capable, which matches its suspend-path role.

## `sources/bpf-next/drivers/soc/loongson/Makefile`
- Purpose: build rules for Loongson-2 SoC support.
- Important symbols/config: `loongson2_guts.o` and `loongson2_pm.o`.
- Dependencies/integration: one tristate-driven object and one bool-driven object.
- Risks/study notes: none.

## `sources/bpf-next/drivers/soc/loongson/loongson2_guts.c`
- Purpose: Loongson-2 GUTS platform driver that reads the SVR/chip-identification block and registers a `soc_device`.
- Important symbols/config: `struct scfg_guts`, global `guts`, `loongson2_soc_die[]` matcher, `loongson2_guts_get_svr()`, and `core_initcall(loongson2_guts_init)`.
- Dependencies/integration: DT match `loongson,ls2k-chipid`, MMIO resource 0, root-node `model`/`compatible`, and `soc_device_register()`.
- Risks/study notes: uses static global `soc_dev_attr`/`soc_dev`, so it is effectively singleton. Endianness is controlled by a DT boolean. Only one die pattern (`2K1000`) is visible here, so unknown SVRs fall back to generic `"Loongson"` family naming.

## `sources/bpf-next/drivers/soc/loongson/loongson2_pm.c`
- Purpose: Loongson-2 PM controller driver providing power-button input, wake-status management, IRQ-based wake handling, and suspend-to-RAM plumbing.
- Important symbols/config: singleton `loongson2_pm`; PM register offsets/bit definitions; suspend ops `loongson2_suspend_ops`; `loongson2_power_button_init()` and IRQ handler `loongson2_pm_irq_handler()`.
- Dependencies/integration: DT match `loongson,ls2k0500-pmc`, MMIO + IRQ resource, LoongArch suspend helpers, optional `loongson,suspend-address` property, input subsystem, and child population for reboot/poweroff helpers.
- Risks/study notes: global singleton state means only one controller is expected. Power button IRQs are ignored while `suspended` is true except for wake bookkeeping. `input_allocate_device()` error check uses `if (!dev)` instead of checking `button`, which looks like a bug and could miss allocation failure.
