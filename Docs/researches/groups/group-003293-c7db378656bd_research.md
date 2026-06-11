## `sources/bpf-next/drivers/soc/qcom/smsm.c`
Purpose: Qualcomm SMSM driver for cross-processor single-bit state exchange over SMEM, with outgoing bit updates, subscription-based remote kicks, and inbound IRQ fanout via irqdomains.

Important symbols/configuration: `struct qcom_smsm` owns shared-memory pointers, host/entry tables, and mailbox/syscon interrupt transport; `smsm_update_bits()` is the exported `qcom_smem_state_ops.update_bits`; `smsm_intr()` compares `remote_state` against `last_value` and cascades nested IRQs; `smsm_mask_irq()/smsm_unmask_irq()/smsm_set_irq_type()` manipulate subscription bits and edge policy; `smsm_get_size_info()` reads optional SMEM sizing (`SMEM_SMSM_SIZE_INFO`) and falls back to `SMSM_DEFAULT_NUM_ENTRIES/HOSTS`.

Dependencies/integration: Depends on Qualcomm SMEM/SMEM-state APIs, DT child nodes for local state and interrupt-controller entries, mailbox or syscon IPC backends, Linux irqdomain/nested IRQ infrastructure. `qcom_smsm_probe()` allocates/gets shared SMEM regions, registers the local state provider, and instantiates per-remote inbound interrupt domains.

Risks/study notes: Shared-memory indexing is subtle: `states + local_host` and `intr_mask + row * num_hosts` assume SMSM layout correctness. Ordering matters: `wmb()` after writing local state ensures kicks are not observed before state. Probe/unwind mixes mailbox and irqdomain cleanup paths; verify DT `reg` values stay within `num_entries`. `last_value` is updated with `xchg()` in IRQ path but bit-level updates in `unmask` are lockless.

## `sources/bpf-next/drivers/soc/qcom/socinfo.c`
Purpose: Registers Qualcomm SoC identity with the generic `soc_device` interface and, under `CONFIG_DEBUG_FS`, exposes parsed SMEM socinfo/image-version data.

Important symbols/configuration: Huge `soc_id[]` table maps DT/SMEM numeric IDs to product names. `socinfo_machine()` performs linear lookup. `qcom_socinfo_probe()` reads `SMEM_HW_SW_BUILD_ID`, sets `family`, `machine`, `soc_id`, `revision`, optional `serial_number`, registers the SoC, seeds entropy with the raw SMEM blob, and initializes debugfs. `socinfo_debugfs_init()` conditionally decodes fields by `info->fmt` version via fallthrough switch, and also publishes image version tables (`SMEM_IMAGE_VERSION_TABLE`, `_2`).

Dependencies/integration: Uses Qualcomm SMEM ABI (`struct socinfo` from `<linux/soc/qcom/socinfo.h>`), sysfs SoC bus, debugfs, and `dt-bindings/arm/qcom,ids.h` constants.

Risks/study notes: The debugfs parser relies on `info_size` bounds only for some variable-offset arrays; fixed-field access assumes the struct layout version is valid. Image-version enumeration switches tables at index 32 and does minimal error handling after the first fetch. `socinfo_machine()` is O(n); acceptable at probe, but table maintenance is error-prone.

## `sources/bpf-next/drivers/soc/qcom/spm.c`
Purpose: Qualcomm SAW/SPM power controller driver that programs low-power sequences and, on supported v1.1 hardware, exposes voltage control through the regulator framework.

Important symbols/configuration: `struct spm_reg_data` packages SoC-specific register offsets, control words, PMIC data, micro-sequences, low-power start indices, and optional regulator metadata. Multiple static `spm_reg_*` instances encode per-SoC register programming. `spm_set_low_power_mode()` writes `SPM_REG_SPM_CTL` start index and enable bit. Regulator path uses `spm_set_voltage_sel()`, `smp_set_vdd_v1_1()`, and `spm_register_regulator()`; voltage writes are forced onto the owning CPU via `smp_call_function_single()`.

Dependencies/integration: Bound by DT `compatible` entries in `spm_match_table`; uses MMIO programming, regulator core, CPU topology (`qcom,saw` phandles), and platform init via `arch_initcall`.

Risks/study notes: `__iowrite32_copy()` writes the sequence array as 32-bit words from a `u8 seq[]`; correctness depends on array packing and unused zero padding. Voltage programming is CPU-affine and assumes target CPU is online/reachable. `spm_register_write_sync()` busy-loops indefinitely until readback matches. AVS handling in `smp_set_vdd_v1_1()` temporarily disables AVS and polls `STS1`; failure logs but still re-enables AVS.

## `sources/bpf-next/drivers/soc/qcom/trace-aoss.h`
Purpose: Tracepoint definitions for Qualcomm AOSS message send and completion events.

Important symbols/configuration: `TRACE_EVENT(aoss_send)` captures only the message string; `TRACE_EVENT(aoss_send_done)` captures the string and return code. `TRACE_SYSTEM` is `qcom_aoss`, and `TRACE_INCLUDE_FILE` is `trace-aoss`.

Dependencies/integration: Standard Linux ftrace tracepoint generation via `<linux/tracepoint.h>` and `<trace/define_trace.h>`; intended to be included by the AOSS driver implementation.

Risks/study notes: Only string payload and result code are recorded, so higher-level context must come from the caller. Header follows normal multi-read guards.

## `sources/bpf-next/drivers/soc/qcom/trace-rpmh.h`
Purpose: Tracepoints for RPMh transaction send and completion.

Important symbols/configuration: `rpmh_tx_done` logs driver name, TCS mode, first command address/data from `struct tcs_request`; `rpmh_send_msg` logs state (`sleep`/`wake`/`active`), header, address/data, and `wait` bit from `struct tcs_cmd`. `TRACE_SYSTEM` is `rpmh`.

Dependencies/integration: Requires `rpmh-internal.h` for `struct rsc_drv`, `struct tcs_request`, `struct tcs_cmd`, and RPMh state enums.

Risks/study notes: Both events only record command 0 of a request, so multi-command TCS payloads are partially visible. Good for timing/correlation, not full protocol reconstruction.

## `sources/bpf-next/drivers/soc/qcom/trace-smp2p.h`
Purpose: Tracepoints for Qualcomm SMP2P negotiation, SSR acknowledgement, inbound notifications, and local bit updates.

Important symbols/configuration: `smp2p_ssr_ack`, `smp2p_negotiate`, `smp2p_notify_in`, and `smp2p_update_bits` log device/client names and protocol state. `smp2p_negotiate` prints feature flags with `SMP2P_FEATURE_SSR_ACK`.

Dependencies/integration: Relies on `struct smp2p_entry` and the SMP2P core definitions from the including C file; uses `dev_name()` for stable textual identity.

Risks/study notes: Feature flag printing currently knows only `SMP2P_FEATURE_SSR_ACK`; future flags would need explicit extension or traces will be harder to interpret.

## `sources/bpf-next/drivers/soc/qcom/trace_icc-bwmon.h`
Purpose: Single tracepoint for Qualcomm ICC bandwidth monitor updates.

Important symbols/configuration: `qcom_bwmon_update` records monitor `name` plus measured, upward, and downward bandwidth in kbps. `TRACE_SYSTEM` is `icc_bwmon`.

Dependencies/integration: Generic tracepoint header. `TRACE_INCLUDE_PATH` is explicitly relative to `../../drivers/soc/qcom/`, unlike the other local headers.

Risks/study notes: Path override is important for trace codegen; moving the header without adjusting it would break trace generation.

## `sources/bpf-next/drivers/soc/qcom/ubwc_config.c`
Purpose: Static SoC-to-UBWC capability database exported as `qcom_ubwc_config_get_data()`.

Important symbols/configuration: Many `static const struct qcom_ubwc_cfg_data` instances encode encoder/decoder version, swizzle levels, bank spread, highest bank bit, and macrotile mode per SoC. `qcom_ubwc_configs[]` maps machine compatibles to those structs. `qcom_ubwc_config_get_data()` uses `of_machine_get_match_data()` and returns `ERR_PTR(-EINVAL)` if no match exists.

Dependencies/integration: Depends on `<linux/soc/qcom/ubwc.h>` ABI and machine-compatible matching rather than per-device probing.

Risks/study notes: This is effectively ABI/config data, so wrong `highest_bank_bit` or version fields can corrupt clients system-wide. Several entries have TODO comments for LPDDR4 variants, so the database intentionally encodes approximations. Some platforms intentionally expose “no UBWC” with only `highest_bank_bit`.

## `sources/bpf-next/drivers/soc/qcom/wcnss_ctrl.c`
Purpose: RPMSG control plane for WCNSS bring-up: query firmware version, upload NV binary in fragments, wait for cold-boot completion, then populate child devices.

Important symbols/configuration: `struct wcnss_ctrl` holds the RPMSG endpoint and completions. `wcnss_ctrl_smd_callback()` handles `WCNSS_VERSION_RESP`, `WCNSS_DOWNLOAD_NV_RESP`, and `WCNSS_CBC_COMPLETE_IND`. `wcnss_request_version()` sends a header-only request. `wcnss_download_nv()` loads `firmware-name` or default `NVBIN_FILE`, fragments into `NV_FRAGMENT_SIZE` payloads, and waits for final ACK. `qcom_wcnss_open_channel()` exports helper creation of secondary RPMSG endpoints.

Dependencies/integration: Uses RPMSG transport, firmware loader, DT child population, and downstream users of exported `qcom_wcnss_open_channel()`.

Risks/study notes: Fragment send loop only waits for one completion after all fragments, so protocol assumes a single final response. No `reinit_completion()` before requests; probe currently issues each flow once, so it works, but repeated reuse would need care. Pointer arithmetic on `const void *data` relies on compiler extension common in kernel code.

## `sources/bpf-next/drivers/soc/renesas/Kconfig`
Purpose: Kconfig entry point for Renesas SoC support, selecting family/platform support and feature drivers.

Important symbols/configuration: `SOC_RENESAS` selects `GPIOLIB`, `PINCTRL`, and `SOC_BUS`. Hidden family symbols (`ARCH_RCAR_GEN*`, `ARCH_RMOBILE`, `ARCH_RZG2L`, `ARCH_RZN1`) centralize common selects. ARM/ARM64/RISCV sections expose individual SoCs. Feature drivers include `PWC_RZV2M`, `RST_RCAR`, `RZN1_IRQMUX`, `SYSC_RZ`, and specific `SYSC_*`/`SYS_*` variants.

Dependencies/integration: This file controls which source files in the Renesas `Makefile` are reachable and which infrastructure gets selected automatically.

Risks/study notes: Several SoC symbols default `y if ARCH_RENESAS`, so enabling the umbrella option on supported architectures pulls in broad support. The `ARCH_R9A07G043` symbol is reused in both ARM64 and RISCV blocks, which is intentional but worth tracking.

## `sources/bpf-next/drivers/soc/renesas/Makefile`
Purpose: Build wiring for Renesas SoC drivers.

Important symbols/configuration: `renesas-soc.o` is always first under `CONFIG_SOC_RENESAS` because it uses `soc_device_register()`. `r9a06g032-smp.o` is gated by `CONFIG_SMP`. Newer RZ system-controller variants are built from `r9a08g045-sysc.o`, `r9a08g046-sysc.o`, `r9a09g047-sys.o`, `r9a09g056-sys.o`, `r9a09g057-sys.o`. Family/common pieces include `pwc-rzv2m.o`, `rcar-rst.o`, `rzn1_irqmux.o`, and `rz-sysc.o`.

Dependencies/integration: Mirrors Kconfig symbols one-to-one.

Risks/study notes: Object ordering matters only lightly here, but the comment on `renesas-soc.o` indicates early SoC registration expectations.

## `sources/bpf-next/drivers/soc/renesas/pwc-rzv2m.c`
Purpose: Power controller driver for RZ/V2M providing two GPIO-like outputs and optional system power-off support.

Important symbols/configuration: `struct rzv2m_pwc_priv` stores MMIO base, `gpio_chip`, and cached channel-enable bits because the hardware register is write-only. `rzv2m_pwc_gpio_set()` writes BIT16/17 as write-enables plus BIT0/1 payload. `rzv2m_pwc_poweroff()` programs reset/clock/poweroff registers and waits 150 ms. Probe initializes default zero outputs, registers the GPIO chip, and optionally installs a power-off handler if `renesas,rzv2m-pwc-power` is present.

Dependencies/integration: Platform MMIO, GPIO subsystem, and generic system-off handler API.

Risks/study notes: Readback is synthetic from `ch_en_bits`, so state is only accurate if all writes go through this driver. GPIO range is fixed to two outputs; out-of-range writes are rejected only in `direction_output`, not `set`.

## `sources/bpf-next/drivers/soc/renesas/r9a06g032-smp.c`
Purpose: Secondary CPU bring-up for Renesas R9A06G032 dual-core CA7.

Important symbols/configuration: `r9a06g032_smp_prepare_cpus()` reads CPU1 `cpu-release-addr`, tolerating 32-bit or 64-bit DT property width, logs it, and ioremaps it as `cpu_bootaddr`. `r9a06g032_smp_boot_secondary()` writes `secondary_startup` physical address to that location and sends a wakeup IPI under `cpu_lock`. Registration is via `CPU_METHOD_OF_DECLARE("renesas,r9a06g032-smp", ...)`.

Dependencies/integration: ARM SMP ops, DT CPU nodes, bootloader-provided `cpu-release-addr`.

Risks/study notes: Only CPU1 is handled. The comment explains secure vs non-secure boot paths; correctness depends on bootloader rewriting DT when secure BOOTADDR is inaccessible.

## `sources/bpf-next/drivers/soc/renesas/r9a08g045-sysc.c`
Purpose: SoC-specific register-access policy and ID metadata for the RZ/G3S system controller.

Important symbols/configuration: Defines readable/writeable register whitelists for XSPI, GETH, PCIe, I2C/I3C, USB power-ready, and PCIe reset registers. `rzg3s_sysc_soc_id_init_data` sets family, expected ID `0x85e0447`, device-ID offset `0xa04`, and masks.

Dependencies/integration: Exported `rzg3s_sysc_init_data` is consumed by the generic `rz-sysc.c` driver to build a regmap/syscon and register SoC identity.

Risks/study notes: Access control is explicit-switch based; missing a register here means regmap clients cannot legally touch it even if hardware supports it.

## `sources/bpf-next/drivers/soc/renesas/r9a08g046-sysc.c`
Purpose: RZ/G3L variant of the RZ system-controller metadata and regmap access policy.

Important symbols/configuration: Similar whitelist structure to G3S, but register set includes `SYS_PWRRDY_N` and `SYS_IPCONT_SEL_CLONECH`. `rzg3l_sysc_soc_id_init_data` expects ID `0x87d9447`.

Dependencies/integration: Consumed by `rz-sysc.c` via `rzg3l_sysc_init_data`.

Risks/study notes: Copyright year is 2026, which stands out relative to neighboring files but is not semantically relevant. Max register is `0xe2c`, so later offsets are blocked by regmap.

## `sources/bpf-next/drivers/soc/renesas/r9a09g047-sys.c`
Purpose: RZ/G3E system-controller variant with richer SoC identification printing.

Important symbols/configuration: `rzg3e_sys_print_id()` reads `SYS_LSI_PRR` and `SYS_LSI_MODE` to report dual vs quad CA55 and whether Ethos-U55/NPU is enabled, then warns if CA55 PLL is not 1.7 GHz. Regmap whitelist covers OTP trim, SPI mapping, VSP clock, GbE, PCIe routing, and ADC config. Expected ID is `0x8679447` at offset `0x304`.

Dependencies/integration: Hooks into generic `rz-sysc` via `print_id`.

Risks/study notes: Print logic interprets hardware-disable bits directly; if future silicon repurposes bits, the informational string could mislead userspace.

## `sources/bpf-next/drivers/soc/renesas/r9a09g056-sys.c`
Purpose: RZ/V2N system-controller metadata plus feature-string derivation from PRR and mode bits.

Important symbols/configuration: `rzv2n_sys_print_id()` synthesizes a model suffix from GPU (`Mali-G31`), ISP (`Mali-C55`), and security-engine presence, using `41 + feature_flags` in the printed product number. It also checks CA55 PLL mode. Regmap whitelist is focused on OTP trim, GbE, PCIe, and ADC registers. Expected ID is `0x867d447`.

Dependencies/integration: Same generic `rz-sysc` consumption model.

Risks/study notes: The constructed `%sn%d` naming is compact but opaque; understanding the exact SKU mapping requires this arithmetic. Feature flag naming uses `SYS_RZV2N_FEATURE_C55` for ISP presence.

## `sources/bpf-next/drivers/soc/renesas/r9a09g057-sys.c`
Purpose: RZ/V2H system-controller variant with PCIe channel 0/1 access policy and extended ID printout.

Important symbols/configuration: `rzv2h_sys_print_id()` reports GPU/ISP presence and checks CA55 PLL speed. Read/write whitelist includes duplicated PCIe register groups for channels 0 and 1 plus global `SYS_PCIE_MODE`. Expected ID is `0x847a447`.

Dependencies/integration: Integrated through generic `rz-sysc`.

Risks/study notes: Like the other SYS variants, the file is mostly policy data; correctness lives in matching the actual hardware register map.

## `sources/bpf-next/drivers/soc/renesas/rcar-rst.c`
Purpose: Early reset/WDT helper for R-Car/RZ/G families, plus optional realtime-core boot-address programming.

Important symbols/configuration: `struct rst_config` captures MODEMR offset and SoC-specific hooks. `rcar_rst_init()` finds the DT match, maps registers, caches `saved_mode`, optionally enables watchdog reset, and installs `rcar_rst_set_rproc_boot_addr_func`. `rcar_rst_set_gen3_rproc_boot_addr()` programs `CR7BAR` after validating 256 KiB alignment. Public APIs are `rcar_rst_read_mode_pins()` and exported `rcar_rst_set_rproc_boot_addr()`.

Dependencies/integration: Early init, DT compatible matching, low-level MMIO, consumers of `linux/soc/renesas/rcar-rst.h`.

Risks/study notes: Global state (`rcar_rst_base`, callback pointer) assumes one matching reset block. The Gen3 rproc boot-address path rejects misaligned addresses and writes the address twice, second time with enable bit set.

## `sources/bpf-next/drivers/soc/renesas/renesas-soc.c`
Purpose: Early SoC identification for older Renesas families not handled by the newer generic RZ SYSC path.

Important symbols/configuration: Static `renesas_family` and `renesas_soc` tables map DT root compatibles to family names and expected IDs. `renesas_ids[]` describes alternate chip-ID sources (`bsid`, `prr`, `r9a07g0xx-sysc`, `r9a09g011-sys`). `renesas_soc_init()` matches the root compatible, maps chip-ID registers or hardcoded fallback addresses, extracts revision formatting per ID source, validates expected IDs, prints detection, and registers a `soc_device`.

Dependencies/integration: Runs at `early_initcall`, depends on root DT compatibility and optional ID-provider nodes.

Risks/study notes: This path and `rz-sysc.c` both register SoC identities but cover different platforms. Revision decoding is per-source and special-cases broken PRR values for R-Car M3-W ES1.1/ES1.3. The fallback to hardcoded physical register addresses is legacy-sensitive.

## `sources/bpf-next/drivers/soc/renesas/rz-sysc.c`
Purpose: Generic RZ system-controller platform driver that registers the SoC with `soc_device` and publishes a constrained syscon regmap.

Important symbols/configuration: `rz_sysc_soc_init()` derives `soc_id` text from the matched compatible, reads the device-ID register, extracts revision/specific ID with masks from `struct rz_sysc_soc_id_init_data`, validates expected ID, optionally calls SoC-specific `print_id`, and registers the SoC. `rz_sysc_probe()` maps MMIO, builds a `regmap_config` from the matched `struct rz_sysc_init_data`, creates a regmap, and registers it with `of_syscon_register_regmap()`.

Dependencies/integration: Consumes per-SoC `*_init_data` from the sibling files and struct definitions from `rz-sysc.h`. Registered as `subsys_initcall`, so other SYSC clients can later obtain the syscon regmap.

Risks/study notes: `soc_id` extraction assumes compatibles contain `"vendor,soc-suffix"` and a `-` delimiter. The regmap is intentionally sparse via function pointers; clients cannot access unspecified registers through syscon.

## `sources/bpf-next/drivers/soc/renesas/rz-sysc.h`
Purpose: Shared metadata ABI for Renesas RZ SYSC variants.

Important symbols/configuration: `struct rz_sysc_soc_id_init_data` defines family, expected ID, ID register location/masks, and optional `print_id()` hook. `struct rz_sysc_init_data` defines the SoC-ID metadata plus regmap readable/writeable callbacks and maximum register. The file declares the exported per-SoC init-data objects.

Dependencies/integration: Used by `rz-sysc.c` and each SoC-specific SYSC/SYS implementation.

Risks/study notes: The comment typo says `struct rz_syc_soc_id_init_data`; code is correct. This header is the contract that keeps the generic driver decoupled from concrete register maps.

## `sources/bpf-next/drivers/soc/renesas/rzn1_irqmux.c`
Purpose: Programs the RZ/N1 GPIO interrupt multiplexer from DT `interrupt-map`.

Important symbols/configuration: Output lines are fixed to GIC SPI 103-110. `rzn1_irqmux_parent_args_to_line_index()` validates the parent interrupt specifier is `GIC_SPI` with three cells and maps SPI number to mux line index. `rzn1_irqmux_probe()` verifies child `#interrupt-cells = <1>` and `#address-cells = <0>`, iterates parsed `interrupt-map` entries, rejects duplicate output lines via bitmap, and writes each source hwirq to the corresponding register slot.

Dependencies/integration: DT interrupt-map parser, GIC binding constants, simple MMIO programming.

Risks/study notes: The driver trusts `child_imap[0]` as the source hwirq because address cells are zero. It performs one-shot setup only; no runtime reconfiguration or readback validation.

## `sources/bpf-next/drivers/soc/rockchip/Kconfig`
Purpose: Kconfig menu for Rockchip SoC helper drivers.

Important symbols/configuration: `ROCKCHIP_GRF` is bool and defaults on for `ARCH_ROCKCHIP`; `ROCKCHIP_IODOMAIN` is tristate and depends on OF; `ROCKCHIP_DTPM` is tristate, depends on `DTPM && m`, and describes the platform DTPM hierarchy.

Dependencies/integration: Gates the three sources in the Rockchip `Makefile`.

Risks/study notes: `ROCKCHIP_DTPM` being module-only (`&& m`) means it cannot be built-in alongside built-in DTPM consumers.

## `sources/bpf-next/drivers/soc/rockchip/Makefile`
Purpose: Build mapping for Rockchip SoC support objects.

Important symbols/configuration: `grf.o`, `io-domain.o`, and `dtpm.o` are compiled under `CONFIG_ROCKCHIP_GRF`, `CONFIG_ROCKCHIP_IODOMAIN`, and `CONFIG_ROCKCHIP_DTPM` respectively.

Dependencies/integration: Direct reflection of Kconfig.

Risks/study notes: None beyond the Kconfig/module constraints.

## `sources/bpf-next/drivers/soc/rockchip/dtpm.c`
Purpose: Declares a static Dynamic Thermal Power Management hierarchy for RK3399.

Important symbols/configuration: `rk3399_hierarchy[]` is an `__initdata` tree with a root virtual node, a `package` virtual node, six CPU DT nodes, and one GPU DT node. `rockchip_dtpm_match_table[]` matches only `rockchip,rk3399`. Init/exit call `dtpm_create_hierarchy()` and `dtpm_destroy_hierarchy()`.

Dependencies/integration: DTPM core and DT node paths such as `/cpus/cpu@100` and `/gpu@ff9a0000`. `MODULE_SOFTDEP("pre: panfrost cpufreq-dt")` hints expected providers.

Risks/study notes: DT paths are hard-coded strings, so any binding/path changes break the hierarchy. There is no runtime probing fallback.

## `sources/bpf-next/drivers/soc/rockchip/grf.c`
Purpose: Early initialization of Rockchip General Register Files defaults for multiple SoCs.

Important symbols/configuration: `struct rockchip_grf_value` entries encode register writes, mostly using high-word masked fields via `FIELD_PREP_WM16_CONST`. Per-SoC `rockchip_grf_info` tables describe fixes like disabling auto JTAG switching, selecting PWM muxing, or forcing USB3 OTG mode bits. `rockchip_grf_init()` iterates all matching available nodes, gets their syscon regmap, and writes each default.

Dependencies/integration: Syscon regmap access, DT-compatible matching, postcore init ordering.

Risks/study notes: These are unconditional writes on every matching node; they assume firmware either left defaults or that Linux-owned defaults are always preferable. Errors are logged but do not abort boot.

## `sources/bpf-next/drivers/soc/rockchip/io-domain.c`
Purpose: Maintains SoC IO-domain voltage selection bits in sync with supply regulators to avoid overvoltage damage.

Important symbols/configuration: `struct rockchip_iodomain_soc_data` provides GRF offset, supply-name mapping, optional init hook, and optional custom write function. Generic `rockchip_iodomain_write()` writes a bit per rail with high-word mask semantics; RK3568 uses `rk3568_iodomain_write()` because its registers are split/nonuniform. `rockchip_iodomain_notify()` handles pre/post/abort voltage-change events and updates the domain before increases. Probe resolves the GRF regmap, acquires optional regulators, validates initial voltage, writes the initial domain config, and registers regulator notifiers.

Dependencies/integration: Regulator framework, syscon/regmap, DT `compatible` and optional parent syscon or legacy `rockchip,grf` phandle.

Risks/study notes: This is safety-critical: voltages above `MAX_VOLTAGE_3_3` are treated as potentially SoC-damaging. Notification ordering logic is subtle and depends on regulator event semantics. Optional-supply handling means absent rails are simply ignored, which is correct for partial domains but easy to misread.

## `sources/bpf-next/drivers/soc/samsung/Kconfig`
Purpose: Kconfig menu for Samsung/Exynos SoC helper drivers.

Important symbols/configuration: `EXYNOS_CHIPID`, `EXYNOS_USI`, and `EXYNOS_PMU` are the main drivers; ARM-only helpers are split into `EXYNOS_ASV_ARM` and `EXYNOS_PMU_ARM_DRIVERS`. Additional options cover PM memory CRC checking and `EXYNOS_REGULATOR_COUPLER`.

Dependencies/integration: Several symbols select `MFD_SYSCON`, `SOC_BUS`, `MFD_CORE`, or `REGMAP_MMIO`. Defaults are architecture-aware, especially for Exynos ARM64.

Risks/study notes: `SAMSUNG_PM_CHECK` can be expensive by design. `EXYNOS_ASV_ARM` and `EXYNOS_PMU_ARM_DRIVERS` are intentionally excluded on ARMv8.

## `sources/bpf-next/drivers/soc/samsung/Makefile`
Purpose: Build composition for Samsung SoC support.

Important symbols/configuration: `exynos_chipid.o` is a composite of `exynos-chipid.o` and `exynos-asv.o`; `exynos_pmu.o` is a composite of `exynos-pmu.o` and `gs101-pmu.o`. Legacy ARM PMU objects are built separately under `CONFIG_EXYNOS_PMU_ARM_DRIVERS`.

Dependencies/integration: Mirrors the Kconfig split between common, ARM-specific, and feature-specific sources.

Risks/study notes: Composite objects mean interfaces between `exynos-chipid.c` and `exynos-asv.c`, and between `exynos-pmu.c` and SoC PMU data files, are intra-module contracts rather than exported-module APIs.

## `sources/bpf-next/drivers/soc/samsung/exynos-asv.c`
Purpose: Adaptive Supply Voltage support that adjusts CPU OPP voltages based on chip binning/fuse information.

Important symbols/configuration: `exynos_asv_init()` reads product ID from ChipID regmap, selects a SoC-specific probe function (`exynos5422_asv_init` only in this visible subset), waits for CPU0 OPPs to exist, optionally reads `samsung,asv-bin`, initializes subsystem back-pointers, and then updates OPPs. `exynos_asv_update_cpu_opps()` matches CPU DT compatibles to `asv->subsys[]`, finds exact OPPs by frequency, computes new voltage via `opp_get_voltage()`, and calls `dev_pm_opp_adjust_voltage()`. `exynos_asv_update_opps()` deduplicates by shared `opp_table` and refreshes the energy model with `em_dev_update_chip_binning()`.

Dependencies/integration: Depends on OPP core, energy model, CPU device discovery, and SoC-specific ASV data from `exynos5422-asv.*`.

Risks/study notes: Only visible SoC support is Exynos5800/5422-class. Exact-frequency OPP matching means DT OPP tables must align with ASV tables. Voltage updates are in-place, so later consumers see binned voltages transparently.

## `sources/bpf-next/drivers/soc/samsung/exynos-asv.h`
Purpose: Shared ASV data structures and helpers.

Important symbols/configuration: `struct exynos_asv_table` is a flat row/column table; `struct exynos_asv_subsys` describes one CPU cluster/subsystem; `struct exynos_asv` stores regmap, two subsystems, voltage callback, selected group/table, optional SG usage, and DT bin override. Inline helpers read table entries, frequency column 0, and voltage columns offset by group.

Dependencies/integration: Included by `exynos-asv.c` and SoC-specific ASV implementations.

Risks/study notes: `subsys[2]` hardcodes support for two subsystems/clusters in the shared structure.

## `sources/bpf-next/drivers/soc/samsung/exynos-chipid.c`
Purpose: Exynos ChipID driver that identifies the SoC/revision, registers it with `soc_device`, and optionally initializes ASV.

Important symbols/configuration: `struct exynos_chipid_variant` describes revision-register layout and whether a dedicated efuse MMIO regmap is needed. `soc_ids[]` maps masked product IDs to names. `exynos_chipid_get_chipid_info()` reads product/revision fields, handling three layout styles: single-register, dual-register, and GS101 efuse-based. `exynos_chipid_probe()` obtains regmap, parses chip info, fills `soc_device_attribute`, registers the SoC, then calls `exynos_asv_init()`.

Dependencies/integration: Syscon or direct MMIO regmap, DT-compatible match data, `soc_device_register`, and ASV support.

Risks/study notes: `exynos_chipid_get_efuse_regmap()` uses a local `regmap_config` whose `max_register` initializer references `reg_config.reg_stride`; that self-reference is unusual but valid in C only if compiler accepts it as designated-init evaluation context. Unknown product IDs fail probe. Actual SoC registration is deferred by the core, as noted in the comment.

## `sources/bpf-next/drivers/soc/samsung/exynos-pmu.c`
Purpose: Common Exynos PMU driver providing PMU regmap access, SoC-specific system-powerdown programming, and GS101-specific CPU hotplug/idle workarounds.

Important symbols/configuration: Global `pmu_base_addr` and `pmu_context` back helper APIs `pmu_raw_readl()/writel()` and `exynos_sys_powerdown_conf()`, which emits register tables and callbacks from `struct exynos_pmu_data`. Probe selects either a secure custom regmap (`tensor_sec_*`) or syscon regmap, optionally sets up GS101 CPU PM interactions with `google,pmu-intr-gen-syscon`, and populates child devices. GS101-specific paths use raw-spinlock-protected state, CPU PM notifier, CPUHP callbacks, and reboot/suspend flags to coordinate ACPM/firmware hints in `CPU_INFORM` and interrupt-generator registers.

Dependencies/integration: PMU match data from SoC-specific files, syscon/regmap, MFD, CPU hotplug and CPU PM frameworks, optional secure monitor hooks.

Risks/study notes: The GS101 paths are concurrency-heavy and deliberately use raw spinlocks because CPU PM notifiers can run with IRQs disabled. `exynos_get_pmu_regmap_by_phandle()` uses driver lookup to detect whether probe finished and returns `-EPROBE_DEFER` otherwise. Child population failure is only logged.

## `sources/bpf-next/drivers/soc/samsung/exynos-pmu.h`
Purpose: Shared PMU metadata and helper declarations.

Important symbols/configuration: `struct exynos_pmu_conf` describes one register offset and per-system-powerdown values. `struct exynos_pmu_data` bundles optional config tables, secure-regmap policy, CPU hotplug quirk flag, init/powerdown callbacks, and access tables. Header declares exported SoC PMU data objects plus secure-regmap helper functions.

Dependencies/integration: Consumed by the common PMU driver and SoC-specific PMU data files.

Risks/study notes: The common driver treats missing fields as optional; individual SoC data files define only the pieces they need.

## `sources/bpf-next/drivers/soc/samsung/exynos-regulator-coupler.c`
Purpose: Exynos-specific regulator coupler that balances voltages across coupled rails while preserving current voltage when consumers have not yet imposed constraints.

Important symbols/configuration: `regulator_get_optimal_voltage()` derives target bounds from all coupled regulators, uses current voltages when consumers provide no minimum, enforces `max_spread`, and reports whether a regulator is already “done”. `exynos_coupler_balance_voltage()` repeatedly picks the coupled regulator with the largest delta to its optimal voltage and steps it toward balance. Registration happens only on `samsung,exynos5800`.

Dependencies/integration: Regulator core internals (`coupling_desc`, `regulator_check_consumers`, `regulator_set_voltage_rdev`).

Risks/study notes: This is a policy override of generic regulator-core coupling logic; it assumes kernel-internal regulator APIs and coupling semantics. The iterative algorithm depends on all coupled rdev mutexes being held by the caller.

## `sources/bpf-next/drivers/soc/samsung/exynos-usi.c`
Purpose: Configures Samsung Exynos USI blocks to expose UART/SPI/I2C functionality and optionally keeps clocks running for RX/HWACG needs.

Important symbols/configuration: `struct exynos_usi_variant` differentiates USIv1 vs USIv2 capabilities, SW_CONF masks, clock names, and valid mode range. `exynos_usi_set_sw_conf()` writes protocol selection into a sysreg offset obtained from `samsung,sysreg`. USIv2 additionally needs local USI block enable/reset handling in `exynos_usi_enable()`. Probe parses `samsung,mode`, optional `samsung,clkreq-on`, gets clocks, maps registers for USIv2, configures the block, registers cleanup via `devm_add_action_or_reset()`, and populates child protocol devices.

Dependencies/integration: DT bindings from `dt-bindings/soc/samsung,exynos-usi.h`, syscon regmap, clock bulk API, platform child population, and PM resume reconfiguration.

Risks/study notes: Mode validation is variant-specific. USIv1 leaves clocks prepared/enabled after configuration, whereas USIv2 toggles them around register writes and resets on cleanup. Resume only reconfigures, relying on devres state for the rest.

## `sources/bpf-next/drivers/soc/samsung/exynos3250-pmu.c`
Purpose: Exynos3250-specific PMU powerdown tables and setup hooks.

Important symbols/configuration: `exynos3250_pmu_config[]` is a large register/value matrix indexed by `SYS_AFTR`, wake-AFTR, and sleep. `exynos3250_powerdown_conf_extra()` enables `SC_FEEDBACK`, disables `SC_COUNTER`, and programs duration registers for full sleep. `exynos3250_pmu_init()` sets ACE/ACP skip behavior, enables standby-WFI sequencing, and asserts `PS_HOLD`.

Dependencies/integration: Exposed as `exynos3250_pmu_data` to the common PMU driver.

Risks/study notes: These tables are hardware-sequencing data rather than code logic; wrong entries would break suspend/resume or reset behavior. Comments note feedback/counter semantics that matter when comparing with other Exynos generations.

## `sources/bpf-next/drivers/soc/samsung/exynos4-pmu.c`
Purpose: PMU register tables for Exynos4210, Exynos4212, and Exynos4412.

Important symbols/configuration: `exynos4210_pmu_config[]` defines the baseline Exynos4 low-power register programming. `exynos4x12_pmu_config[]` adjusts for 4212/4412, adding ISP/coreblock and memory-option differences. `exynos4412_pmu_config[]` adds CORE2/CORE3-specific entries. The file exports three `struct exynos_pmu_data` objects: baseline 4210, 4212, and 4412 with extra config.

Dependencies/integration: Consumed by the common PMU driver when matching respective compatibles.

Risks/study notes: The visible logic is entirely declarative. Some comments flag register fields that “should be set other field”, indicating hardware nuances encoded by magic constants.

## `sources/bpf-next/drivers/soc/samsung/exynos5250-pmu.c`
Purpose: Exynos5250-specific PMU tables plus custom initialization and powerdown pre-configuration.

Important symbols/configuration: `exynos5250_pmu_config[]` is the SoC register/value matrix. `exynos5250_pmu_init()` clears watchdog-reset masking so PMU honors WDT reset requests. `exynos5_powerdown_conf()` enables both `SC_FEEDBACK` and `SC_COUNTER`, sets `SKIP_DEACTIVATE_ACEACP_IN_PWDN`, and disables WFI/WFE handling in selected option registers before low-power entry.

Dependencies/integration: Exported as `exynos5250_pmu_data`.

Risks/study notes: Like other PMU data files, this is mostly hardware policy encoded as constants. The explicit watchdog-reset handling is a notable behavior difference from some other generations.
