## `sources/bpf-next/include/linux/smsc911x.h`
- Purpose: platform-data contract for the `smsc911x` Ethernet MAC/PHY driver on non-DT/board-file style systems.
- Important symbols: `struct smsc911x_platform_config` carries IRQ polarity/type, bus `shift`, `flags`, `phy_interface`, and an optional `mac[ETH_ALEN]`. Flags select 16/32-bit bus mode, internal vs external PHY, MAC persistence, and software FIFO byte swapping.
- Dependencies/integration: depends on `linux/phy.h` for `phy_interface_t` and `linux/if_ether.h` for `ETH_ALEN`; intended to be attached through `platform_device.dev.platform_data`.
- Risks/study notes: `SMSC911X_SWAP_FIFO` is explicitly a workaround for endian/bus-routing faults, so it is easy to misuse. `USE_16BIT` and `USE_32BIT` look mutually exclusive in practice, but the header does not enforce that.

## `sources/bpf-next/include/linux/smscphy.h`
- Purpose: register definitions and shared helper prototypes for SMSC/Microchip PHY drivers.
- Important symbols: MII register numbers (`MII_LAN83C185_*`), interrupt bits, power/energy state bits, tunable/probe helpers, and LAN874x WoL MMD register/bit definitions.
- Dependencies/integration: consumes `struct phy_device`, `irqreturn_t`, and `struct ethtool_tunable`; this header centralizes common PHYLIB-facing hooks like `smsc_phy_config_intr()`, `lan87xx_read_status()`, and WoL-related constants.
- Risks/study notes: interrupt masks mix literal shifts and `BIT()`, so callers need to keep width/sign expectations straight. `MII_LAN83C185_ISF_INT_ALL` is `0x0e`, which does not mean “all bits” in the obvious sense and deserves checking against driver logic.

## `sources/bpf-next/include/linux/soc/actions/owl-sps.h`
- Purpose: minimal API for Actions Semi Owl SPS power-gating control.
- Important symbols: single function `owl_sps_set_pg(void __iomem *base, u32 pwr_mask, u32 ack_mask, bool enable)`.
- Dependencies/integration: expects an MMIO base plus separate power-request and acknowledgment masks; intended for SoC power-domain or reset code.
- Risks/study notes: all semantics are in the implementation, so callers must know correct register layout and polling behavior externally.

## `sources/bpf-next/include/linux/soc/airoha/airoha_offload.h`
- Purpose: public interface for Airoha PPE/NPU offload integration, including packet checks, traffic-control hookup, WLAN messaging, and DMA descriptor layout.
- Important symbols: `struct airoha_ppe_dev` and `struct airoha_npu` expose callback tables; `struct airoha_npu_rx_dma_desc` and `struct airoha_npu_tx_dma_desc` are `__packed` hardware ABI structs; many `NPU_*` masks describe descriptor bitfields; WLAN set/get command enums define firmware message IDs.
- Dependencies/integration: tied to `CONFIG_NET_AIROHA` and `CONFIG_NET_AIROHA_NPU`; when disabled, inline stubs return `NULL`, `0`, or `-EOPNOTSUPP`. Uses `sk_buff`, `spinlock_t`, `work_struct`, `regmap`, DMA addresses, and a forward-declared `airoha_foe_stats`.
- Risks/study notes: inline wrappers dereference ops unconditionally when config is enabled, so returned objects must be fully initialized. `__packed` descriptor layout is ABI-critical; any consumer must match endianness, alignment, and exact mask semantics.

## `sources/bpf-next/include/linux/soc/amd/isp4_misc.h`
- Purpose: tiny shared constant header for AMD ISP4 support.
- Important symbols: `AMDISP_I2C_ADAP_NAME`.
- Dependencies/integration: likely used as a stable adapter-name string across ISP/I2C glue code.
- Risks/study notes: purely string ABI; renaming would break name-based matching if any code relies on it.

## `sources/bpf-next/include/linux/soc/amlogic/meson-canvas.h`
- Purpose: API for Meson “canvas” buffer-slot allocation/configuration used by display/video blocks.
- Important symbols: wrap modes, block modes, endian-swap constants; opaque `struct meson_canvas`; lifecycle/config functions `get`, `alloc`, `free`, `config`.
- Dependencies/integration: consumers obtain a provider from a `struct device`, allocate a canvas ID, then program address/stride/height/format parameters.
- Risks/study notes: `wrap` is documented as “undocumented”, so driver users are depending on reverse-engineered semantics. `addr`/`stride`/`height` are raw `u32` values with no validation contract visible here.

## `sources/bpf-next/include/linux/soc/andes/irq.h`
- Purpose: Andes SoC/CPU interrupt and CSR constant definitions.
- Important symbols: PMU IRQ number `ANDES_RV_IRQ_PMOVI`, SLI cause base, and CSR addresses `ANDES_CSR_SLIE`, `SLIP`, `SCOUNTEROF`.
- Dependencies/integration: meant for RISC-V Andes interrupt/PMU support code.
- Risks/study notes: header is constants-only; correctness depends entirely on matching privileged-architecture/SoC definitions.

## `sources/bpf-next/include/linux/soc/apple/rtkit.h`
- Purpose: client-facing IPC library API for Apple RTKit co-processors.
- Important symbols: `struct apple_rtkit_shmem`, callback table `struct apple_rtkit_ops`, opaque `struct apple_rtkit`, and lifecycle/state/message APIs such as `*_init`, `boot`, `quiesce`, `shutdown`, `start_ep`, `send_message`, `poll`.
- Dependencies/integration: depends on `device`, DMA/coherent memory, `mailbox_client`, and completion-based async message submission. Callbacks split early atomic handling from worker-thread handling, and optionally override shared-memory allocation/mapping.
- Risks/study notes: API has strict context rules documented in comments; misuse across atomic/process context boundaries is a major hazard. `apple_rtkit_send_message()`’s completion only signals FIFO submission, not end-to-end processing.

## `sources/bpf-next/include/linux/soc/apple/sart.h`
- Purpose: API for Apple SART DMA allowlist management.
- Important symbols: `devm_apple_sart_get()`, `apple_sart_add_allowed_region()`, `apple_sart_remove_allowed_region()`.
- Dependencies/integration: client drivers fetch the SART via device-tree `apple,sart` linkage, then explicitly whitelist DMA physical regions before use.
- Risks/study notes: removal requires the exact same `paddr` and `size` used for add; region bookkeeping mismatches will likely leak or fail cleanup.

## `sources/bpf-next/include/linux/soc/apple/tunable.h`
- Purpose: representation and application API for boot-stage-provided Apple hardware tunables.
- Important symbols: flexible-array `struct apple_tunable` with counted `[offset, mask, value]` tuples; `devm_apple_tunable_parse()` and `apple_tunable_apply()`.
- Dependencies/integration: parsing is DT-driven and resource-bounded via `struct resource *res`; application writes masked MMIO updates against a mapped register range.
- Risks/study notes: this is effectively a data-driven MMIO patch mechanism, so bounds checking and trust in boot-provided data matter. `__counted_by(sz)` makes the array length part of the ABI contract.

## `sources/bpf-next/include/linux/soc/brcmstb/brcmstb.h`
- Purpose: small helper API for Broadcom STB SoC ID/revision extraction and runtime SoC queries.
- Important symbols: inline `BRCM_ID()`/`BRCM_REV()`, plus `brcmstb_get_family_id()` and `brcmstb_get_product_id()` behind `CONFIG_SOC_BRCMSTB`.
- Dependencies/integration: consumers can compile unconditionally because disabled builds get zero-return stubs.
- Risks/study notes: `BRCM_ID()` has two decode paths based on `reg >> 28`, so callers must pass the raw register format expected by this helper.

## `sources/bpf-next/include/linux/soc/cirrus/ep93xx.h`
- Purpose: shared types for EP93xx SoC identification and auxiliary regmap devices.
- Important symbols: `enum ep93xx_soc_model`, chip revision macros, `struct ep93xx_regmap_adev`, and `to_ep93xx_regmap_adev()`.
- Dependencies/integration: uses `auxiliary_bus`, `container_of`, `regmap`, `spinlock_t`, and function pointers for synchronized `write`/`update_bits`.
- Risks/study notes: the struct exposes low-level locking and write hooks directly, so users must honor its serialization model. `spinlock_t` is forward-declared before Linux headers, so include ordering is intentional.

## `sources/bpf-next/include/linux/soc/dove/pmu.h`
- Purpose: PMU initialization contract for Marvell Dove power domains.
- Important symbols: `struct dove_pmu_domain_initdata`, `struct dove_pmu_initdata`, `dove_init_pmu_legacy()`, and `dove_init_pmu()`.
- Dependencies/integration: initdata carries MMIO bases, IRQ info, and domain descriptors with power/reset/isolation masks.
- Risks/study notes: legacy init exposes raw pointers and masks, so board/platform code must provide consistent register mapping and domain ordering.

## `sources/bpf-next/include/linux/soc/ixp4xx/cpu.h`
- Purpose: CPU type and feature-fuse detection helpers for Intel IXP4xx.
- Important symbols: CP15 ID masks/values, feature-register bit definitions, `cpu_is_ixp42x/43x/46x()`, and `cpu_ixp4xx_features(struct regmap *rmap)`.
- Dependencies/integration: depends on `read_cpuid_id()` when `CONFIG_ARCH_IXP4XX` is enabled and on `regmap_read()` for fuse extraction from `IXP4XX_EXP_CNFG2`.
- Risks/study notes: feature register is inverted, and A0 silicon has special-case masking; callers should not cache naive raw values. Compile-time stubs zero everything outside the target arch.

## `sources/bpf-next/include/linux/soc/ixp4xx/npe.h`
- Purpose: public API for IXP4xx Network Processing Engine control and messaging.
- Important symbols: MMIO register layout `struct npe_regs`, runtime handle `struct npe`, helper `npe_name()`, and operations for run-state, message send/recv, firmware loading, request/release.
- Dependencies/integration: uses `regmap`, MMIO, `struct device`, and an external `npe_names[]` table.
- Risks/study notes: register layout and firmware messaging are hardware ABI surfaces; no config guards or stubs here, so inclusion assumes the subsystem is built.

## `sources/bpf-next/include/linux/soc/ixp4xx/qmgr.h`
- Purpose: Queue Manager API and register definitions for IXP4xx.
- Important symbols: queue counts/lengths, status/IRQ/watermark constants, `struct qmgr_regs`, push/pop/status APIs, IRQ registration, and queue request/release helpers.
- Dependencies/integration: raw MMIO queue manager interface with optional `DEBUG_QMGR` path that tracks queue descriptions.
- Risks/study notes: request/release must run outside IRQ context, explicitly documented. The debug and non-debug APIs differ by macro wrapping, so call sites must use `qmgr_request_queue()` rather than hardcoding the internal symbol.

## `sources/bpf-next/include/linux/soc/marvell/octeontx2/asm.h`
- Purpose: architecture-specific atomic/LMT helper macros for Marvell OcteonTX2/CN10K on arm64.
- Important symbols: `otx2_lmt_flush()`, `cn10k_lmt_flush()`, and `otx2_atomic64_fetch_add()`, each implemented with inline LSE assembly.
- Dependencies/integration: only active on `CONFIG_ARM64`; non-arm64 builds get inert fallback macros/expressions.
- Risks/study notes: these helpers are tightly coupled to specific instruction semantics (`ldeor`, `steorl`, `ldadda`) and memory-ordering expectations. Fallback macros are compile-only shims, not functional emulation.

## `sources/bpf-next/include/linux/soc/marvell/silicons.h`
- Purpose: small helper for Marvell silicon-family detection.
- Important symbols: `CN20K_CHIPID` and `is_cn20k(struct pci_dev *pdev)`.
- Dependencies/integration: arm64-only meaningful implementation checks `pdev->subsystem_device & 0xFF`.
- Risks/study notes: this is a very narrow match on subsystem-device low byte; callers should treat it as family detection, not full SKU discrimination.

## `sources/bpf-next/include/linux/soc/mediatek/dvfsrc.h`
- Purpose: client API for MediaTek DVFSRC request/query interface.
- Important symbols: `enum mtk_dvfsrc_cmd`, `mtk_dvfsrc_send_request()`, and `mtk_dvfsrc_query_info()`.
- Dependencies/integration: available behind `CONFIG_MTK_DVFSRC`; otherwise stubs return `-ENODEV`, allowing unconditional call sites.
- Risks/study notes: API uses generic `u32 cmd`/`u64 data` and `int *data`, so type discipline is entirely by command convention.

## `sources/bpf-next/include/linux/soc/mediatek/infracfg.h`
- Purpose: central register/bit definition header for MediaTek infracfg bus protection, clamp, and reset sequencing across many SoCs.
- Important symbols: large sets of `*_PROT_EN_*`, `*_STA*`, clamp, reset, and per-domain mask macros; exported helpers `mtk_infracfg_set_bus_protection()` and `_clear_bus_protection()`.
- Dependencies/integration: consumers pair SoC-specific register offsets and masks with a `regmap` to coordinate power-domain isolation and interconnect quiescing.
- Risks/study notes: this header is pure register metadata, so mixing masks between SoCs is an obvious failure mode. Some domains require multi-step sequences encoded only by naming (`STEP1`, `2ND`, etc.), not by API structure.

## `sources/bpf-next/include/linux/soc/mediatek/mtk-cmdq.h`
- Purpose: comprehensive public API for building and submitting MediaTek CMDQ/GCE command packets.
- Important symbols: address helpers, SPR indexes, logic-op enum, `cmdq_operand`, `cmdq_client_reg`, `cmdq_client`, and many packet-construction APIs for writes, masked writes, reads, logic ops, polling, events, jumps, DMA moves, and EOC.
- Dependencies/integration: depends on mailbox/CMDQ mailbox headers and is gated by `CONFIG_MTK_CMDQ`; disabled builds provide error stubs. `cmdq_client_reg` abstracts MMIO access by either subsystem ID or physical base.
- Risks/study notes: the API surface is broad and low-level; address-splitting (`CMDQ_ADDR_HIGH/LOW`) and internal register assignment are easy to misuse. Comments note that some polling instructions block all GCE threads, which is a major integration concern.

## `sources/bpf-next/include/linux/soc/mediatek/mtk-mmsys.h`
- Purpose: helper API for MediaTek display MMSYS routing and block configuration.
- Important symbols: `enum mtk_ddp_comp_id`, `enum mtk_dpi_out_format_con`, and helpers like `mtk_mmsys_ddp_connect()`, `*_disconnect()`, `*_dpi_fmt_config()`, merge/HDR/mixer/VPP config functions.
- Dependencies/integration: integrates display pipeline components with optional `struct cmdq_pkt *` so settings can be issued synchronously or through CMDQ.
- Risks/study notes: `enum mtk_ddp_comp_id` is shared identity/ABI across multiple display helpers and mutex code, so ordering stability matters.

## `sources/bpf-next/include/linux/soc/mediatek/mtk-mutex.h`
- Purpose: API for MediaTek display/multimedia hardware mutex control.
- Important symbols: opaque `struct mtk_mutex`, module and SOF index enums, and lifecycle/control functions such as `get`, `prepare`, `add_comp`, `enable`, `enable_by_cmdq`, `write_mod`, and `write_sof`.
- Dependencies/integration: callers add DDP components and module indices to a mutex instance to synchronize display/MDP pipelines, optionally via CMDQ.
- Risks/study notes: this header references `enum mtk_ddp_comp_id` without declaring or including it, so consumers need correct include ordering. `void *pkt` in `mtk_mutex_enable_by_cmdq()` weakens type safety compared with other CMDQ-facing APIs.

## `sources/bpf-next/include/linux/soc/mediatek/mtk_sip_svc.h`
- Purpose: MediaTek SiP SMC call-number definitions.
- Important symbols: standard error codes, `MTK_SIP_SMC_CONVENTION`, `MTK_SIP_SMC_CMD(fn_id)`, and command IDs for DVFSRC and IOMMU control.
- Dependencies/integration: expects ARM SMCCC macros/types from external includes at call sites; convention switches between SMC32 and SMC64 based on `CONFIG_ARM64`.
- Risks/study notes: no include for SMCCC symbols here, so transitive inclusion matters. Function IDs are hard ABI with firmware/secure monitor.

## `sources/bpf-next/include/linux/soc/mediatek/mtk_wed.h`
- Purpose: public interface for MediaTek WED/WO offload, DMA ring management, and WLAN integration.
- Important symbols: queue counts, WO command enum, packed `struct mtk_wed_bm_desc`, `struct mtk_wed_ring`, `struct mtk_wed_device`, `struct mtk_wed_ops`, and many active/disabled helper macros.
- Dependencies/integration: behind `CONFIG_NET_MEDIATEK_SOC_WED`; active attach path uses RCU to acquire `mtk_soc_wed_ops`. `mtk_wed_device` embeds both ring state and WLAN-driver-provided callbacks/config, covering PCIe/platform bus variants.
- Risks/study notes: many helpers are macros that assume `dev->ops` is valid after attach; ordering and lifetime around RCU/detach matter. `enum mtk_wed_bus_tye` appears misspelled in the type name, which is harmless but easy to propagate.

## `sources/bpf-next/include/linux/soc/mmp/cputype.h`
- Purpose: CPU/chip-ID detection helpers for MMP2/MMP3.
- Important symbols: external `mmp_chip_id` and predicates `cpu_is_mmp2()`, `cpu_is_mmp3()`, `cpu_is_mmp3_a0()`, `cpu_is_mmp3_b0()`.
- Dependencies/integration: relies on `read_cpuid_id()` and build-time machine config symbols such as `CONFIG_MACH_MMP2_DT`.
- Risks/study notes: detection combines CPUID class bits with board-populated `mmp_chip_id`; either source being wrong breaks identification.

## `sources/bpf-next/include/linux/soc/nxp/lpc32xx-misc.h`
- Purpose: miscellaneous LPC32xx SoC helper API for IRAM access, PHY interface setup, and loopback control.
- Important symbols: `lpc32xx_return_iram()`, `lpc32xx_set_phy_interface_mode()`, `lpc32xx_loopback_set()`, plus non-arch stubs.
- Dependencies/integration: intended for Ethernet/low-level platform code; disabled builds safely noop or return zero/NULL.
- Risks/study notes: `lpc32xx_return_iram()` exposes both virtual and DMA addresses, so callers own consistency between mapping and DMA use.

## `sources/bpf-next/include/linux/soc/pxa/cpu.h`
- Purpose: broad CPU-ID detection macro set for PXA2xx/PXA3xx families.
- Important symbols: many `__cpu_is_*` and `cpu_is_*()` macros, all derived from `read_cpuid_id()`, plus aggregate family checks `cpu_is_pxa2xx()`, `cpu_is_pxa3xx()`, `cpu_is_pxa93x()`.
- Dependencies/integration: compile-time feature gating makes unsupported-family checks constant `0`; enabled families use statement-expression macros.
- Risks/study notes: macro ordering is subtle: `__cpu_is_pxa3xx()` references `__cpu_is_pxa93x(id)` before its later definition, relying on preprocessor behavior across the whole file. These are macros, not functions, so side-effecting arguments would be dangerous.

## `sources/bpf-next/include/linux/soc/pxa/mfp.h`
- Purpose: full PXA/MMP multi-function pin (MFP) numbering, configuration encoding, and optional runtime configuration API.
- Important symbols: huge pin-number enum, `mfp_cfg_t` bitfield layout, macros for AF/drive/LPM/pull encoding, convenience builders `MFP_CFG*`, address-map helpers, and runtime APIs `mfp_init_*`, `mfp_read/write`, `mfp_config*`.
- Dependencies/integration: when `CONFIG_PXA3xx` or `CONFIG_ARCH_MMP` is enabled, platform code can map pin numbers to MFPR register offsets and batch program them.
- Risks/study notes: the 32-bit config encoding is effectively an ABI between board code and pinctrl-like low-level code. The enum mixes literal GPIO numbering with SoC-specific named pins, so cross-SoC reuse must be careful.

## `sources/bpf-next/include/linux/soc/pxa/smemc.h`
- Purpose: API for PXA static memory controller and legacy clock-frequency helpers.
- Important symbols: socket timing setters, SDRAM row/memclkdiv queries, `pxa_smemc_get_mdrefr()`, and legacy `pxa25x_get_clk_frequency_khz()` / `pxa27x_get_clk_frequency_khz()`.
- Dependencies/integration: memory-controller and PCMCIA platform code use these to tune timings and inspect controller state.
- Risks/study notes: comments explicitly mark some clock helpers as legacy stopgaps pending full clock-framework conversion.

## `sources/bpf-next/include/linux/soc/qcom/apr.h`
- Purpose: core public API and packet format definitions for Qualcomm APR/GPR messaging bus.
- Important symbols: APR/GPR header structs, packed wire formats, message-type/version macros, response payload structs, `struct apr_device`, `struct apr_driver`, registration helpers, and send/port-allocation APIs.
- Dependencies/integration: tied to a custom `aprbus`, `dt-bindings` service/domain IDs, and device-driver model integration. GPR port callbacks carry per-port private data and lock state.
- Risks/study notes: wire structs use packed bitfields and mixed-width fields, so layout assumptions are compiler/endianness sensitive. The APR/GPR split is visible but co-located, so users must choose the correct header family.

## `sources/bpf-next/include/linux/soc/qcom/geni-se.h`
- Purpose: public register map, helpers, and runtime API for Qualcomm GENI serial engines.
- Important symbols: transfer/protocol enums, `struct geni_se`, ICC path structs, extensive register/bit definitions, inline helpers for protocol reads, command setup/cancel/abort, and FIFO depth/width queries, plus non-inline resource/DMA/ICC/firmware APIs.
- Dependencies/integration: active only with `CONFIG_QCOM_GENI_SE`; uses MMIO, clocks, interconnect paths, DMA mapping, and parent wrapper context. FIFO-depth helpers branch on QUP hardware version via `geni_se_get_qup_hw_version()`.
- Risks/study notes: many helpers directly program sequencer registers, so they are order-sensitive and protocol-agnostic by design. Version-aware FIFO depth decoding is easy to get wrong elsewhere; this header centralizes that rule.

## `sources/bpf-next/include/linux/soc/qcom/irq.h`
- Purpose: Qualcomm-specific IRQ-domain wakeup classification helpers.
- Important symbols: `GPIO_NO_WAKE_IRQ`, domain-flag definitions `IRQ_DOMAIN_FLAG_QCOM_PDC_WAKEUP` and `_MPM_WAKEUP`, and `irq_domain_qcom_handle_wakeup()`.
- Dependencies/integration: extends generic `irq_domain` flags to differentiate whether wake configuration happens at TLMM or PDC/MPM layers.
- Risks/study notes: flags reuse `IRQ_DOMAIN_FLAG_NONCORE << n`, so compatibility depends on no conflicting local consumers.

## `sources/bpf-next/include/linux/soc/qcom/llcc-qcom.h`
- Purpose: Qualcomm LLCC client/EDAC interface and data-structure definitions.
- Important symbols: many LLCC usecase IDs, `struct llcc_slice_desc`, EDAC register metadata structs, `struct llcc_drv_data`, and slice lifecycle APIs (`getd`, `putd`, `activate`, `deactivate`, size/id queries) behind `CONFIG_QCOM_LLCC`.
- Dependencies/integration: uses `regmap`, `mutex`, `refcount_t`, and per-slice descriptors to coordinate LLCC allocations across clients.
- Risks/study notes: slice activation/deactivation is reference-counted, so lifetime mismatches can leak cache allocations. The usecase ID table is de facto shared ABI between firmware/DT/config and clients.

## `sources/bpf-next/include/linux/soc/qcom/mdt_loader.h`
- Purpose: Qualcomm MDT firmware image loading API.
- Important symbols: MDT type/reloc bits, `qcom_mdt_get_size()`, `qcom_mdt_load()`, `qcom_mdt_pas_load()`, `qcom_mdt_load_no_init()`, `qcom_mdt_read_metadata()`.
- Dependencies/integration: gated by `CONFIG_QCOM_MDT_LOADER`; integrates with generic firmware blobs, PAS/SCM contexts, device memory regions, and relocation-base reporting.
- Risks/study notes: callers must distinguish normal load, PAS-backed load, and “no init” load paths. Metadata-reading returns pointers or `ERR_PTR`, so error handling is pointer-encoded.

## `sources/bpf-next/include/linux/soc/qcom/pdr.h`
- Purpose: Process Domain Restart helper API layered on QMI service-registry notifications.
- Important symbols: service-name/path length limits, opaque `pdr_handle`/`pdr_service`, service-state enum, and APIs for allocating a handle, adding lookups, restarting a PD, and releasing the handle.
- Dependencies/integration: includes `qcom/qmi.h`; callback-based state notifications deliver `state` and `service_path` to clients.
- Risks/study notes: service-state values are magic constants, not small enums, so equality checks need exact values. No config guards here, so this is a hard dependency for users.

## `sources/bpf-next/include/linux/soc/qcom/pmic_glink.h`
- Purpose: client API for Qualcomm PMIC GLINK channels.
- Important symbols: owner IDs for battmgr/USB-C, message types `REQ_RESP` and `NOTIFY`, wire header `struct pmic_glink_hdr`, and client allocation/register/send APIs.
- Dependencies/integration: client creation is devres-managed and supports both message callbacks and PDR callbacks.
- Risks/study notes: no config stubs are provided, so consumers assume PMIC GLINK support is linked. Wire header fields are little-endian and fixed-width, making this an ABI boundary.

## `sources/bpf-next/include/linux/soc/qcom/qcom-pbs.h`
- Purpose: client API for Qualcomm PBS event triggering.
- Important symbols: opaque `struct pbs_dev`, `qcom_pbs_trigger_event()`, and `get_pbs_client_device()`, with `CONFIG_QCOM_PBS` stubs.
- Dependencies/integration: clients obtain a PBS handle from their device, then trigger bitmap-coded events.
- Risks/study notes: bitmap semantics are not documented here; callers need external knowledge of event mapping.

## `sources/bpf-next/include/linux/soc/qcom/qcom_aoss.h`
- Purpose: Qualcomm AOSS QMP messaging API.
- Important symbols: opaque `struct qmp`, `qmp_send()`, `qmp_get()`, `qmp_put()`, with `CONFIG_QCOM_AOSS_QMP` stubs.
- Dependencies/integration: device drivers acquire a QMP transport handle from a device and send formatted commands.
- Risks/study notes: `qmp_send()` is variadic, so format-string correctness is part of the API contract. Disabled builds return `-ENODEV`/`ERR_PTR`.

## `sources/bpf-next/include/linux/soc/qcom/qmi.h`
- Purpose: generic Qualcomm QMI helper library API, including wire format, schema description, transport context, transactions, and service discovery.
- Important symbols: `struct qmi_header`, message type constants, schema descriptors `struct qmi_elem_info`, common result/error codes, service IDs, `struct qmi_handle`, `struct qmi_txn`, `struct qmi_msg_handler`, and all init/send/encode/decode/txn APIs.
- Dependencies/integration: built on QRTR sockets, workqueues, IDR-based transaction tracking, and callback-driven lookup/server management.
- Risks/study notes: `qmi_elem_info` is the key encode/decode schema ABI; mistakes there corrupt message layout silently. Incoming-message handling can bypass normal decoding via `ops.msg_handler`, so integration paths can diverge.

## `sources/bpf-next/include/linux/soc/qcom/smd-rpm.h`
- Purpose: constants and write API for Qualcomm SMD RPM resource requests.
- Important symbols: active/sleep state IDs, many fourcc-like resource type constants, common key IDs, request struct `clk_smd_rpm_req`, and `qcom_rpm_smd_write()`.
- Dependencies/integration: clients serialize resource requests to RPM using state, resource type/id, and packed key/value payloads.
- Risks/study notes: resource IDs are opaque numeric fourccs; incorrect endianness assumptions would be fatal. The header exposes only write, not read/ack semantics.

## `sources/bpf-next/include/linux/soc/qcom/smem.h`
- Purpose: shared-memory allocator/query API for Qualcomm SMEM.
- Important symbols: allocation/get/free-space helpers, `qcom_smem_is_available()`, virtual-to-physical translation, SoC ID/feature code accessors, and hardware-spinlock busting by host.
- Dependencies/integration: callers identify items by `(host, item)` and can translate returned shared pointers for DMA/firmware use.
- Risks/study notes: this is low-level shared-state infrastructure; allocation and item numbering must match platform conventions exactly.

## `sources/bpf-next/include/linux/soc/qcom/smem_state.h`
- Purpose: API for bitfield-based Qualcomm SMEM state providers/consumers.
- Important symbols: opaque `struct qcom_smem_state`, provider ops `update_bits`, get/put/update APIs, and provider register/unregister functions with `CONFIG_QCOM_SMEM_STATE` stubs.
- Dependencies/integration: consumers resolve a named state connection plus bit index from a device; providers register against a device node and expose update semantics.
- Risks/study notes: the split between provider registration and consumer lookup suggests cross-subsystem coordination through DT names, which is easy to misconfigure.

## `sources/bpf-next/include/linux/soc/qcom/socinfo.h`
- Purpose: layout and helpers for Qualcomm SMEM socinfo data.
- Important symbols: SMEM item ID, string lengths, version helpers `SOCINFO_MAJOR/MINOR/VERSION`, giant packed-ish `struct socinfo` with version-extended trailing fields, feature-code enum/macros, and product-code macros.
- Dependencies/integration: consumers read this shared structure from SMEM item `SMEM_HW_SW_BUILD_ID` and interpret fields based on `fmt` version.
- Risks/study notes: the struct is version-accumulative rather than tagged unions, so readers must gate field access by format version elsewhere. Feature/product code macros define encoded values but not validation.

## `sources/bpf-next/include/linux/soc/qcom/ubwc.h`
- Purpose: Qualcomm UBWC configuration data structure and convenience helpers.
- Important symbols: `struct qcom_ubwc_cfg_data`, UBWC version constants, `qcom_ubwc_config_get_data()`, and inline helpers for mode selection, minimum access length, macrotile mode, bank spread, and swizzle flags.
- Dependencies/integration: active getter depends on `CONFIG_QCOM_UBWC_CONFIG`; config carries encoder/decoder versions and layout controls used by graphics/display/media blocks.
- Risks/study notes: `qcom_ubwc_get_ubwc_mode()` treats UBWC 1.0 specially and logs an error on inconsistent swizzle state, showing the struct can describe impossible combinations.

## `sources/bpf-next/include/linux/soc/qcom/wcnss_ctrl.h`
- Purpose: helper for opening RPMsg channels to WCNSS control services.
- Important symbols: `qcom_wcnss_open_channel()`, with `CONFIG_QCOM_WCNSS_CTRL` stub that warns and returns `ERR_PTR(-ENXIO)`.
- Dependencies/integration: callers provide a WCNSS handle, channel name, RPMsg RX callback, and private context.
- Risks/study notes: disabled-build stub emits `WARN_ON(1)`, so accidental unconditional use is noisy, not just a silent failure.

## `sources/bpf-next/include/linux/soc/renesas/r9a06g032-sysctrl.h`
- Purpose: one-call helper for R9A06G032 sysctrl DMAMUX programming.
- Important symbols: `r9a06g032_sysctrl_set_dmamux(u32 mask, u32 val)`, gated by `CONFIG_CLK_R9A06G032`.
- Dependencies/integration: likely used by clock/sysctrl-aware DMA clients to update mux selection bits.
- Risks/study notes: interface is mask/value only, so callers must know exact field layout externally.

## `sources/bpf-next/include/linux/soc/renesas/rcar-rst.h`
- Purpose: Renesas R-Car reset-controller helper API.
- Important symbols: `rcar_rst_read_mode_pins()` and `rcar_rst_set_rproc_boot_addr()`, with `CONFIG_RST_RCAR` stubs.
- Dependencies/integration: platform and remoteproc code can query boot-mode pins or program a remote processor boot address.
- Risks/study notes: boot-address programming uses `u64`, signaling SoCs with wider addressability; callers need to handle unsupported hardware via `-ENODEV`.

## `sources/bpf-next/include/linux/soc/renesas/rcar-sysc.h`
- Purpose: simple CPU power control API for Renesas R-Car SYSC.
- Important symbols: `rcar_sysc_power_down_cpu()` and `rcar_sysc_power_up_cpu()`.
- Dependencies/integration: likely used by SMP/hotplug/power-management code.
- Risks/study notes: no stubs or guards here, so the implementation must always exist for users.

## `sources/bpf-next/include/linux/soc/samsung/exynos-chipid.h`
- Purpose: register offsets and bitfield definitions for Exynos CHIPID interpretation.
- Important symbols: product/package/lot/aux-info register offsets and many field masks/shifts, especially for Exynos5422 binning/SG data.
- Dependencies/integration: used by chip-ID and speed-binning code to extract package and auxiliary calibration data.
- Risks/study notes: all fields are raw masks/shifts; misuse across SoC generations is easy because the header mixes generic and Exynos5422-specific definitions.

## `sources/bpf-next/include/linux/soc/samsung/exynos-pmu.h`
- Purpose: Exynos PMU access API and powerdown mode enum.
- Important symbols: `enum sys_powerdown`, `exynos_sys_powerdown_conf()`, and PMU regmap getters, including phandle-based lookup, with `CONFIG_EXYNOS_PMU` stubs.
- Dependencies/integration: callers configure PMU low-power mode globally and optionally fetch regmaps for direct PMU register programming.
- Risks/study notes: `exynos_sys_powerdown_conf()` is declared unconditionally, so there is an always-present implementation requirement unlike the regmap accessors.

## `sources/bpf-next/include/linux/soc/samsung/exynos-regs-pmu.h`
- Purpose: extremely large register-definition header for Samsung/Exynos PMU blocks across many SoCs, plus Tensor GS101 and ExynosAuto variants.
- Important symbols: hundreds of register offsets and option/status bits spanning central sequencing, wakeup, PHY control, per-core/per-domain power registers, retention/isolation, reset, clock-stop/sysclk, and SoC-specific additions.
- Dependencies/integration: this is the shared source of truth for low-level PMU drivers, suspend/resume code, CPU hotplug, PHY power control, and wakeup handling.
- Risks/study notes: the header is intentionally incomplete yet huge; names encode SoC scoping and semantics, so using the wrong generation’s constant is the main hazard. It is purely declarative, meaning sequencing logic lives elsewhere and must interpret “OPTION”, “STATUS”, “DURATION”, and “STEP” registers correctly.

## `sources/bpf-next/include/linux/soc/samsung/s3c-pm.h`
- Purpose: small PM support helpers for Samsung S3C platforms.
- Important symbols: `S3C_PMDBG`, empty inline UART save/restore helpers, and optional memory-check hooks under `CONFIG_SAMSUNG_PM_CHECK`.
- Dependencies/integration: suspend code can call the check hooks unconditionally because disabled builds noop.
- Risks/study notes: UART save/restore are placeholders here, so actual state handling must occur elsewhere or be unnecessary for current builds.

## `sources/bpf-next/include/linux/soc/sunxi/sunxi_sram.h`
- Purpose: claim/release API for Allwinner SRAM controller-managed SRAM blocks.
- Important symbols: `sunxi_sram_claim(struct device *dev)` and `sunxi_sram_release(struct device *dev)`.
- Dependencies/integration: device drivers use device identity as the ownership handle.
- Risks/study notes: no config guards or semantics are visible here; allocation policy and exclusivity live entirely in the implementation.

## `sources/bpf-next/include/linux/soc/ti/k3-ringacc.h`
- Purpose: public API for TI K3 Ring Accelerator queue/ring management.
- Important symbols: ring mode and element-size enums, `struct k3_ring_cfg`, request/free/reset/config/query/push/pop APIs, IRQ lookup, ring-pair allocation, TISCI init data, and DMA-rings init helper.
- Dependencies/integration: integrates with device-tree phandles, DMA-capable devices, optional proxy access, MSI/IRQ, and TI SCI resource management.
- Risks/study notes: ring mode changes semantics substantially: direct ring access vs message/credentials mode. Proxy use is supported only for non-exposed ring modes, so callers must align flags with mode.

## `sources/bpf-next/include/linux/soc/ti/knav_dma.h`
- Purpose: public definitions for TI Keystone Navigator PKTDMA descriptors and channel configuration.
- Important symbols: descriptor bit macros, Tx/Rx config enums and structs, `struct knav_dma_cfg`, cacheline-aligned `struct knav_dma_desc`, and open/close/get-flow/ready APIs behind `CONFIG_KEYSTONE_NAVIGATOR_DMA`.
- Dependencies/integration: clients configure DMA channels in terms of hardware descriptor semantics, free-descriptor queues, thresholds, and direction.
- Risks/study notes: descriptor layout is hardware ABI and contains mixed endian-qualified and native fields (`sw_data[]`), so software/private usage must stay out of hardware-touched regions.

## `sources/bpf-next/include/linux/soc/ti/knav_qmss.h`
- Purpose: API for TI Keystone Navigator QMSS queues and descriptor pools.
- Important symbols: queue type/flag constants, queue control enum, notifier config, queue open/close/control/push/pop APIs, pool create/destroy/descriptor map/unmap helpers, and readiness query.
- Dependencies/integration: queue operations are DMA-address oriented, while pools manage descriptor memory and address translation for those queues.
- Risks/study notes: queue handles are opaque `void *`, so type misuse is easy. Queue IDs include negative sentinel values cast to unsigned, which is deliberate but non-obvious.

## `sources/bpf-next/include/linux/soc/ti/omap1-io.h`
- Purpose: legacy OMAP1 raw-IO helpers and large fixed physical register map for clocks, muxing, ULPD, and related blocks.
- Important symbols: optional `omap_read*/write*` accessors, numerous absolute register addresses, and bit definitions for ULPD/clock control.
- Dependencies/integration: active on `CONFIG_ARCH_OMAP1`, with compile-test stubs otherwise. Comments explicitly prefer `ioremap + __raw_read/write` where possible.
- Risks/study notes: this is old-style absolute-address programming; wrong SoC assumptions or use outside OMAP1 would be catastrophic. Several macros are 16-bit-register oriented even though type signatures are generic.

## `sources/bpf-next/include/linux/soc/ti/omap1-mux.h`
- Purpose: legacy OMAP1 pin-mux enumeration and configuration entry points.
- Important symbols: `enum omap7xx_index`, `enum omap1xxx_index`, and `omap_cfg_reg(unsigned long reg_cfg)` with a stub when `CONFIG_OMAP_MUX` is absent.
- Dependencies/integration: platform code refers to symbolic mux entries rather than raw registers, matching the older non-pinctrl OMAP mux model.
- Risks/study notes: comments explicitly call this global header a historical artifact. The enum values are the ABI for board files using `omap_cfg_reg()`.

## `sources/bpf-next/include/linux/soc/ti/omap1-soc.h`
- Purpose: OMAP1 CPU/revision/class detection macros.
- Important symbols: `omap_rev()`, helpers/macros for revision/class/type extraction, generated `is_omap*()` functions, and `cpu_is_omap*()` macros conditioned on selected SoCs.
- Dependencies/integration: intended for platform code that must discriminate 15xx vs 16xx families and individual SKUs.
- Risks/study notes: preprocessor logic around `MULTI_OMAP1` and `OMAP_NAME` is intricate; behavior changes depending on whether multiple OMAP1 families are built together.

## `sources/bpf-next/include/linux/soc/ti/omap1-usb.h`
- Purpose: shared legacy OMAP USB/OTG register definitions used across platform, UDC, PHY, and OHCI code.
- Important symbols: base addresses for OMAP1/2 UDC/OTG, many OTG register offsets and bitfields, and OMAP1 transceiver-control register definitions.
- Dependencies/integration: comments acknowledge cross-subsystem coupling; multiple drivers rely on this common raw register vocabulary.
- Risks/study notes: this header hardcodes SoC physical addresses and mixes generations, so call sites must choose the right base/constants carefully.

## `sources/bpf-next/include/linux/soc/ti/ti-msgmgr.h`
- Purpose: message payload structure for TI Message Manager mailbox transfers.
- Important symbols: `struct ti_msgmgr_message` with buffer length, pointer, expected RX channel, and RX timeout.
- Dependencies/integration: designed to be passed through `mbox_send_message`; clients must already know SoC-specific message width.
- Risks/study notes: the comment makes message size a platform contract external to the type system, so buffer sizing errors are easy.

## `sources/bpf-next/include/linux/soc/ti/ti_sci_inta_msi.h`
- Purpose: helper API for creating and allocating TI SCI INTA-backed MSI domains.
- Important symbols: `ti_sci_inta_msi_create_irq_domain()` and `ti_sci_inta_msi_domain_alloc_irqs()`.
- Dependencies/integration: ties together fwnodes, MSI domain info, parent irqdomains, TI SCI resources, and device allocation.
- Risks/study notes: this is narrowly scoped IRQ-domain plumbing; no fallback stubs imply direct dependency for callers.
