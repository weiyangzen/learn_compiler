## `sources/bpf-next/drivers/remoteproc/imx_dsp_rproc.c`
- Purpose: i.MX DSP remoteproc driver for HiFi4-class DSPs on i.MX8 variants, with SoC-specific reset/start/stop flows, custom ELF loading, carveout registration, mailbox-based virtqueue signaling, and suspend/resume reload support.
- Important symbols/config: `struct imx_dsp_rproc` owns regmap/reset/mailboxes/clocks/PM state; `struct imx_dsp_rproc_dcfg` wraps generic `imx_rproc_dcfg` plus optional `reset`; address translation tables `imx_dsp_rproc_att_*`; firmware-private resource `struct fw_rsc_imx_dsp` with `FEATURE_SKIP_FW_CONFIRMATION`; module param `no_mailboxes`; platform ops split into MMIO, reset-control, and SCU API modes.
- Dependencies/integration: plugs into `remoteproc` via `imx_dsp_rproc_ops`; uses DT firmware name, reserved-memory regions, optional `mbox-names`, optional `fsl,dsp-ctrl`, reset control `"runstall"`, SCU/SMC services, runtime PM, bulk clocks, and `imx_rproc.h` shared config types.
- Risks/study notes: firmware readiness semantics are dual-mode (`WAIT_FW_CONFIRMATION` can be cleared by resource table or lack of doorbell); custom `memcpy`/`memset` enforce 32-bit IRAM writes and will fail on unaligned destinations; `imx_dsp_rproc_add_carveout()` treats all `ATT_OWN` and non-`vdev0buffer` reserved regions as coredump/carveout memory; system suspend on running DSP may async-reload firmware via `request_firmware_nowait`, so failure paths and state transitions matter.

## `sources/bpf-next/drivers/remoteproc/imx_rproc.c`
- Purpose: main i.MX Cortex-M/CM33/CM7 remoteproc driver covering many SoCs and multiple lifecycle control backends: MMIO reset bits, ARM SMC, SCU API, and SCMI System Manager CPU/LMM protocols.
- Important symbols/config: `struct imx_rproc` tracks address maps, mapped memories, mailbox/workqueue, SCU notifier state, resource ownership, and selected platform ops; large `imx_rproc_att_*` tables define device-to-system address translations; `imx_rproc_ops` wires prepare/attach/detach/start/stop/kick/ELF helpers into remoteproc core; config flags `IMX_RPROC_NEED_CLKS` and `IMX_RPROC_NEED_SYSTEM_OFF`.
- Dependencies/integration: depends on DT compatible match data, optional `mbox-names`, reserved memory, SCU ownership/resource IDs (`fsl,resource-id`, `fsl,entry-address`), syscon/gpr phandles, SCMI CPU/LMM services, PM domains, runtime PM, and remoteproc attach/recovery features.
- Risks/study notes: detached-state logic is central and backend-specific; some platforms only support IPC/attach when Linux does not own the remote core; `imx_rproc_addr_init()` silently caps mappings at `IMX_RPROC_MEM_MAX`; mailbox channels are intentionally re-requested in `start()`/`attach()` because `stop()`/`detach()` free them; SCMI LMM path uses Linux-control probing (`IMX_RPROC_FLAGS_SM_LMM_CTRL`) that gates prepare/start/stop permissions.

## `sources/bpf-next/drivers/remoteproc/imx_rproc.h`
- Purpose: shared i.MX remoteproc configuration header used by both the generic M-core driver and the DSP-specific driver.
- Important symbols/config: `struct imx_rproc_att` models device/system address windows plus flags; `struct imx_rproc_plat_ops` abstracts backend lifecycle operations; `struct imx_rproc_dcfg` carries register bitfields, translation table, feature flags, and SCMI identifiers `cpuid`/`lmid`.
- Dependencies/integration: consumed as static SoC match data in `imx_rproc.c` and wrapped by `imx_dsp_rproc.c`.
- Risks/study notes: comments show `lmid` is “Logcial Machine” typo only; `flags` and `ops` are extensibility points, so understanding concrete callers is necessary before changing layout or semantics.

## `sources/bpf-next/drivers/remoteproc/ingenic_rproc.c`
- Purpose: minimal remoteproc driver for Ingenic JZ47xx VPU/AUX core, handling clock enablement, reset/start/stop via AUX control registers, direct MMIO memory windows, and simple IRQ-driven vring notification.
- Important symbols/config: `struct vpu` stores AUX register base, two clocks (`"vpu"`, `"aux"`), IRQ, and a fixed memory map (`tcsm0`, `tcsm1`, `sram`); `ingenic_rproc_ops` only implements prepare/unprepare/start/stop/kick/`da_to_va`.
- Dependencies/integration: uses named platform resources for `"aux"` and each memory bank, `devm_clk_bulk_get`, and a single IRQ requested `IRQF_NO_AUTOEN`; remoteproc firmware loading relies on generic ELF loader over `da_to_va`.
- Risks/study notes: no custom parse/load logic, no crash recovery path beyond vring IRQs, and no mailbox/resource-table handling; `auto_boot` is globally controlled by module parameter, so behavior is system-wide rather than per-device.

## `sources/bpf-next/drivers/remoteproc/keystone_remoteproc.c`
- Purpose: TI Keystone DSP remoteproc driver with reset/boot-address programming via syscon, IRQ-based vring and exception handling, GPIO-based kicks, and explicit mapping of on-chip SRAM banks.
- Important symbols/config: `struct keystone_rproc` owns internal memory descriptors, reset/syscon/IRQs/GPIO; `keystone_rproc_dsp_boot()` validates 1KB boot alignment and writes `boot_offset`; `keystone_rproc_da_to_va()` supports both DSP-local and SoC bus addresses using `KEYSTONE_RPROC_LOCAL_ADDRESS_MASK`.
- Dependencies/integration: DT must provide alias `rproc`, named memory რეს `"l2sram"`, `"l1pram"`, `"l1dram"`, `ti,syscon-dev` phandle+arg, `"vring"` and `"exception"` IRQs, optional `"kick"` GPIO, and optionally reserved CMA memory.
- Risks/study notes: driver assumes exactly three internal memory resources and exactly two vrings in workqueue handler; it zeroes SRAM at probe time; `kick_gpio` only sets high and never clears here, so hardware must treat it as pulse/level-safe externally.

## `sources/bpf-next/drivers/remoteproc/meson_mx_ao_arc.c`
- Purpose: Amlogic Meson AO ARC remoteproc driver that boots an always-on ARC core from a chunk of SRAM obtained from a genalloc pool, with custom remap/security register programming.
- Important symbols/config: `struct meson_mx_ao_arc_rproc_priv` stores remap/cpu MMIO bases, SRAM allocation info, reset/clock, and SECBUS2 regmap; boot flow programs `AO_REMAP_REG*`, `AO_SECURE_REG0`, resets ARC, then writes translated SRAM base into `AO_CPU_CNTL`; `MESON_AO_RPROC_SRAM_USABLE_BITS` constrains legal physical address bits.
- Dependencies/integration: uses `firmware-name` property if present, SRAM pool phandle `"sram"`, syscon phandle `"amlogic,secbus2"`, named MMIO resources `"remap"` and `"cpu"`, one reset, and one clock.
- Risks/study notes: driver allocates the entire available SRAM pool and exposes it as address space starting at remote `0x0`; start sequence contains hardware-behavior comments based on trial-and-error; uses plain `rproc_add()`/`rproc_del()` rather than devm helpers, so remove path matters.

## `sources/bpf-next/drivers/remoteproc/mtk_common.h`
- Purpose: common register definitions and shared structures for MediaTek SCP remoteproc support.
- Important symbols/config: SoC register offsets and bit masks for MT8183/8186/8188/8192/8195; runtime structures `scp_run`, `scp_ipi_desc`, `mtk_scp_sizes_data`, `mtk_scp_of_data`, `mtk_scp_of_cluster`, `mtk_scp`, and shared IPI buffer layout `struct mtk_share_obj`.
- Dependencies/integration: included by `mtk_scp.c` and `mtk_scp_ipi.c`; `mtk_scp_of_data` is the per-SoC vtable for clock/reset/load/IRQ/address translation behavior.
- Risks/study notes: `mtk_scp` exposes many cross-file invariants: `share_buf`, `recv_buf/send_buf`, `ipi_desc[]`, cluster list/refcount, and rpmsg subdev ownership; changing sizes or register macros affects multiple SoC paths.

## `sources/bpf-next/drivers/remoteproc/mtk_scp.c`
- Purpose: full MediaTek SCP remoteproc implementation, including firmware loading, boot handshake via IPI, SoC-specific SRAM/power/reset sequencing, optional multi-core cluster support, rpmsg subdevice integration, exported client APIs, and suspend handling.
- Important symbols/config: `scp_ops` overrides `load`, `parse_fw`, `start`, `stop`, `da_to_va`; `scp_ipi_init()` locates `.ipi_buffer` or falls back to per-SoC offset; many `mt8183/86/88/92/95_*` helpers encode reset, IRQ, SRAM/L2TCM power, and offset programming; cluster management uses `struct mtk_scp_of_cluster` list plus `l2tcm_refcnt`.
- Dependencies/integration: depends on `mtk_common.h`, `mtk_scp_ipi.c` exported functions, remoteproc ELF helpers, rpmsg helper `mtk_rpmsg_create_rproc_subdev`, reserved DMA memory, child `mediatek,scp-core` platform devices for dual-core variants, and DT-compatible-selected `mtk_scp_of_data`.
- Risks/study notes: boot success depends on `SCP_IPI_INIT` callback waking `run.wq` within 2s; clock handling is unusual because some SoCs use `clk == NULL` and rely on no-op clock paths; dual-core flows use last-created core as cluster drvdata on parent remove; L2TCM refcounting is shared state and must stay balanced across core0/core1 start-stop paths.

## `sources/bpf-next/drivers/remoteproc/mtk_scp_ipi.c`
- Purpose: MediaTek SCP IPI transport layer and SRAM-aligned write helper, exported for SCP clients and used internally by `mtk_scp.c`.
- Important symbols/config: `scp_ipi_register/unregister`, per-ID mutex helpers `scp_ipi_lock/unlock`, `scp_memcpy_aligned()` for word-only SRAM writes, and `scp_ipi_send()` which serializes sends with `send_lock`, polls host-to-SCP doorbell clear, writes payload/metadata, triggers interrupt, and optionally waits for ACK.
- Dependencies/integration: requires initialized `struct mtk_scp` fields from `mtk_scp.c` (`clk`, `cluster->reg_base`, `send_buf`, `ack_wq`, `ipi_id_ack[]`, SoC register offsets from `mtk_common.h`).
- Risks/study notes: `scp_ipi_send()` rejects reserved IDs (`<= SCP_IPI_INIT`, `SCP_IPI_NS_SERVICE`) and assumes caller-provided buffer length fits SoC-specific shared buffer; timeout is hardcoded 2 seconds for register polling and separate ACK wait uses caller-supplied milliseconds; clock is enabled around every send.

## `sources/bpf-next/drivers/remoteproc/omap_remoteproc.c`
- Purpose: TI OMAP/DRA remoteproc driver for DSP/IPU cores, with mailbox kicks, boot register programming, internal memory mapping, optional timers/watchdog timers, runtime PM autosuspend, and system/runtime suspend coordination with remote firmware ACKs.
- Important symbols/config: `struct omap_rproc` holds mailbox, timers, boot data, mapped memories, reset/clock/PM state; `omap_rproc_enable_timers()`/`disable_timers()` acquire and manage DMTimer instances from DT phandles; `omap_rproc_mbox_callback()` handles virtqueue kicks plus control messages from `omap_remoteproc.h`; `_omap_rproc_suspend/resume()` perform remote-assisted suspend and optional IOMMU domain deactivate/activate.
- Dependencies/integration: relies on `firmware-name`, optional `ti,bootreg`, named internal memories from SoC match data, `ti,timers` and optionally `ti,watchdog-timers`, mailbox channel 0, runtime PM, reset array, reserved memory, and OMAP IOMMU/runtime clock support.
- Risks/study notes: PM logic is stateful and subtle: runtime suspend requires remote standby detection, suspend ACK, reset assert, timer stop, and maybe IOMMU deactivate; mailbox payloads mix vring indices with high-value control codes; watchdog timer support is compile-time gated by `CONFIG_OMAP_REMOTEPROC_WATCHDOG`.

## `sources/bpf-next/drivers/remoteproc/omap_remoteproc.h`
- Purpose: shared mailbox protocol definitions for OMAP remoteproc/rpmsg peers.
- Important symbols/config: `enum omap_rp_mbox_messages` reserves high `0xFFFFFFxx` values for ready/pending/crash/echo/abort and suspend lifecycle events, ending with `RP_MBOX_END_MSG`.
- Dependencies/integration: used by `omap_remoteproc.c` to interpret incoming mailbox messages and to emit suspend/echo requests.
- Risks/study notes: driver logic treats values in `[RP_MBOX_READY, RP_MBOX_END_MSG)` as control-plane/non-vring payloads, so protocol compatibility with remote firmware is essential.

## `sources/bpf-next/drivers/remoteproc/pru_rproc.c`
- Purpose: TI PRU/RTU/Tx_PRU remoteproc driver with client-oriented acquisition API, PRU-specific ELF loading/parsing, optional interrupt-map section handling, debugfs support, and PRUSS memory/register control.
- Important symbols/config: `struct pru_rproc` ties PRUSS parent, memory regions (`iram`, `control`, `debug`), firmware override state, custom IRQ mappings, and debug state; exported APIs `pru_rproc_get/put`, `pru_rproc_set_ctable`; custom loader `pru_rproc_load_elf_segments()` distinguishes IRAM vs DRAM and uses 4-byte-safe copies on K3; custom parser `pru_rproc_parse_fw()` loads standard resource table and caches optional `.pru_irq_map`.
- Dependencies/integration: depends on parent PRUSS driver (`struct pruss`, `pruss_cfg_*`), DT `ti,prus`, optional per-client `ti,pruss-gp-mux-sel` and `firmware-name`, remoteproc core, and IRQ domain mapping via PRUSS INTC child node.
- Risks/study notes: PRU ownership is exclusive via `client_np` and sysfs becomes read-only while leased; address spaces are split, so generic `da_to_va` intentionally exposes only data memories while loader uses private IRAM translation; `.pru_irq_map` is validated only at start time and mapping is disposed on stop; K3 IRAM writes require strict 4-byte alignment/count in `pru_rproc_memcpy()`.

## `sources/bpf-next/drivers/remoteproc/pru_rproc.h`
- Purpose: PRU firmware interrupt-map ABI definitions shared between PRU loader and firmware producers.
- Important symbols/config: `struct pruss_int_map` encodes event/channel/host routing; `struct pru_irq_rsc` is packed section header for `.pru_irq_map` with `type`, `num_evts`, and trailing map entries.
- Dependencies/integration: parsed by `pru_rproc.c` and then converted into Linux IRQ mappings against PRUSS INTC.
- Risks/study notes: this is effectively firmware-driver ABI; size/layout/packing changes would break section parsing.

## `sources/bpf-next/drivers/remoteproc/qcom_common.c`
- Purpose: Qualcomm remoteproc helper library providing minidump support, GLINK/SMD/SSR/PDM subdevice lifecycles, dump-segment registration, and shared SSR notifier infrastructure.
- Important symbols/config: minidump TOC/region structs mirror SMEM layout; `qcom_minidump()` swaps normal dump segments for SMEM-described regions when subsystem state is valid; subdevice helpers `qcom_add_*_subdev()` fill `rproc_subdev` callbacks; SSR uses global `qcom_ssr_subsystem_list` keyed by subsystem name and `srcu_notifier_head`.
- Dependencies/integration: uses Qualcomm SMEM, MDT/QCOM firmware metadata, GLINK SMEM and SMD RPMSG transports, auxiliary bus for PD Mapper, remoteproc dump-segment APIs, and QCOM-specific public structs from `qcom_common.h`.
- Risks/study notes: minidump path assumes region table contents are trustworthy and re-populates `rproc->dump_segments` manually; SSR subsystem objects are globally cached and never explicitly destroyed here; GLINK unprepare emits `qcom_glink_ssr_notify()` after shutdown.

## `sources/bpf-next/drivers/remoteproc/qcom_common.h`
- Purpose: public helper declarations and subdevice wrapper structs for Qualcomm remoteproc implementations.
- Important symbols/config: wrapper structs `qcom_rproc_glink`, `qcom_rproc_subdev`, `qcom_rproc_ssr`, `qcom_rproc_pdm`; function declarations for minidump, dump-segment registration, GLINK/SMD/SSR/PDM helpers, and optionally sysmon integration.
- Dependencies/integration: intended for Qualcomm remoteproc drivers to compose common transports/notifications without reimplementing `rproc_subdev` plumbing.
- Risks/study notes: conditional `CONFIG_QCOM_SYSMON` stubs mean callers must tolerate NULL/no-op sysmon behavior.

## `sources/bpf-next/drivers/remoteproc/qcom_pil_info.c`
- Purpose: stores Qualcomm PIL relocation information in a dedicated IMEM region for post-mortem analysis.
- Important symbols/config: global `_reloc` cache holds mapped table; `qcom_pil_info_init()` finds `qcom,pil-reloc-info`, maps and zeroes region, and derives entry count from fixed `PIL_RELOC_ENTRY_SIZE`; `qcom_pil_info_store()` finds or allocates an 8-byte-name slot and writes 64-bit base plus 32-bit size in little-endian layout using two `writel()`s for possibly 4-byte-only alignment.
- Dependencies/integration: DT node with compatible `qcom,pil-reloc-info`; exported symbol `qcom_pil_info_store()` for Qualcomm loaders to publish loaded image placement.
- Risks/study notes: region is initialized lazily and globally under a mutex; name matching is truncated to 8 bytes, so collisions are possible; zeroing the full IMEM region on first init is deliberate and affects all slots.

## `sources/bpf-next/drivers/remoteproc/qcom_pil_info.h`
- Purpose: tiny public header exposing the PIL relocation-info publishing API.
- Important symbols/config: declaration of `qcom_pil_info_store(const char *image, phys_addr_t base, size_t size)`.
- Dependencies/integration: consumed by Qualcomm PIL/remoteproc loaders that want to record relocated image metadata.
- Risks/study notes: header is ABI-thin; semantics live entirely in `qcom_pil_info.c`, especially the 8-byte image name truncation and global shared table behavior.
