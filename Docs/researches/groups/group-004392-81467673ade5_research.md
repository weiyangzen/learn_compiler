## `sources/bpf-next/sound/soc/sof/ipc4.c`
- Purpose: core SOF IPC4 transport/runtime layer, covering reply decoding, message TX/RX, large-config chunking, notification handling, PM hooks, and IPC4 ops registration.
- Important symbols/configuration: `ipc4_status[]` maps firmware status codes; `sof_ipc4_check_reply_status()` translates them to Linux `errno`; `sof_ipc4_tx_msg()` and `sof_ipc4_set_get_data()` implement normal and chunked IPC4 traffic; `sof_ipc4_rx_msg()` handles FW-ready, log-buffer, exception, resource, and module notifications; `ipc4_ops` is the integration vtable.
- Dependencies/integration: wired into generic SOF via `struct sof_ipc_ops`; depends on IPC4 headers/macros, topology/PCM/fw-loader/mtrace ops, mailbox helpers from `ops.h`, and SOF power-state handling.
- Risks: large-config GET is subtle because some GETs also need TX payload, forcing temporary buffer duplication; notification payload growth uses `krealloc()` and a second mailbox read; debug logging behavior changes materially with `CONFIG_SND_SOC_SOF_DEBUG_VERBOSE_IPC`; `sof_ipc4_mic_privacy_state_change()` ignores the send result.
- Study notes: start from `ipc4_ops`, then trace `tx_msg` -> `ipc4_wait_tx_done` -> `get_reply`, and separately `rx_msg` for async firmware behavior.

## `sources/bpf-next/sound/soc/sof/loader.c`
- Purpose: generic SOF firmware loader for requesting firmware files, validating/ext-manifest parsing, resetting the DSP, loading modules, booting firmware, and unloading base firmware.
- Important symbols/configuration: `snd_sof_load_firmware_raw()` builds `fw_filename_prefix/fw_filename` and calls `request_firmware()`; `parse_ext_manifest()` comes from IPC-specific loader ops; `snd_sof_load_firmware_memcpy()` validates and resets before loading to DSP; `snd_sof_run_firmware()` waits on `boot_wait` until `fw_state` advances.
- Dependencies/integration: entirely driven by platform/IPC loader ops under `sdev->ipc->ops->fw_loader` plus platform reset/run hooks from `ops.h`.
- Risks: boot success depends on firmware sending the expected ready notification before `boot_timeout`; error cleanup only releases `basefw.fw`; ext-manifest handling can leave `ret` negative after firmware request succeeded.
- Study notes: this is the generic boot skeleton; platform- and IPC-specific code plugs in through loader ops and FW-ready notification paths.

## `sources/bpf-next/sound/soc/sof/mediatek/Kconfig`
- Purpose: Kconfig entrypoint for MediaTek SOF support.
- Important symbols/configuration: `SND_SOC_SOF_MTK_TOPLEVEL` gates the family; `SND_SOC_SOF_MTK_COMMON` auto-selects `SND_SOC_SOF`, OF support, `SND_SOC_SOF_IPC3`, Xtensa, and compress; SoC-specific toggles are `SND_SOC_SOF_MT8186` and `SND_SOC_SOF_MT8195`.
- Dependencies/integration: MTK support is OF-only here and explicitly tied to `MTK_ADSP_IPC`; this subset is IPC3-only, not IPC4.
- Risks: platform enablement is split across common and per-SoC symbols, so missing `MTK_ADSP_IPC` disables the drivers even if SOF core is present.
- Study notes: this file establishes that the MediaTek code in this subset is using the older IPC3 stack.

## `sources/bpf-next/sound/soc/sof/mediatek/Makefile`
- Purpose: build wiring for MediaTek SOF objects.
- Important symbols/configuration: `mtk-adsp-common.o` is built under `CONFIG_SND_SOC_SOF_MTK_COMMON`; subdirectories `mt8195/` and `mt8186/` are selected by their SoC configs.
- Dependencies/integration: mirrors the Kconfig split between common helpers and per-SoC implementations.
- Risks: none in logic, but it confirms common code is mandatory for both SoCs.
- Study notes: use this as the file-level map for the MTK subtree.

## `sources/bpf-next/sound/soc/sof/mediatek/adsp_helper.h`
- Purpose: shared MediaTek private data definitions for DSP resource mappings and IPC state.
- Important symbols/configuration: `struct mtk_adsp_chip_info` holds physical/virtual bases and sizes for SRAM/DRAM/config/security/bus windows plus DRAM remap offset; `struct adsp_priv` links `snd_sof_dev`, `mtk_adsp_ipc`, clock handles, optional address translation callbacks, and platform-private data.
- Dependencies/integration: included by both MT8186/MT8195 platform files and common MTK helper code.
- Risks: structure fields encode platform assumptions about memory windows and BAR-style mappings; address-translation callbacks exist but are unused in the visible subset.
- Study notes: this is the common per-device state carried in `sdev->pdata->hw_pdata`.

## `sources/bpf-next/sound/soc/sof/mediatek/mt8186/Makefile`
- Purpose: build definition for MT8186/MT8188 SOF support.
- Important symbols/configuration: aggregates `mt8186.o`, `mt8186-clk.o`, and `mt8186-loader.o` into `snd-sof-mt8186.o`.
- Dependencies/integration: enabled by `CONFIG_SND_SOC_SOF_MT8186`.
- Risks: none.
- Study notes: confirms clock, loader, and core driver logic are split into separate translation units.

## `sources/bpf-next/sound/soc/sof/mediatek/mt8186/mt8186-clk.c`
- Purpose: MT8186 DSP clock acquisition and enable/disable sequencing.
- Important symbols/configuration: `adsp_clks[]` names `audiodsp` and `adsp_bus`; `mt8186_adsp_init_clock()` resolves them with `devm_clk_get()`; `mt8186_adsp_clock_on()` enables clocks then programs `ADSP_CK_EN` and `ADSP_UART_CTRL`; `mt8186_adsp_clock_off()` clears those registers and disables clocks.
- Dependencies/integration: uses `struct adsp_priv` from `hw_pdata`, register definitions from `mt8186.h`, and MMIO helpers from `ops.h`.
- Risks: rollback exists only for clock-enable failures, not for later register-programming issues; clock names are DT/clock-provider ABI.
- Study notes: register writes after clock enable show which functional blocks must be live before booting the DSP.

## `sources/bpf-next/sound/soc/sof/mediatek/mt8186/mt8186-clk.h`
- Purpose: MT8186 clock IDs and public prototypes.
- Important symbols/configuration: `enum adsp_clk_id` defines `CLK_TOP_AUDIODSP`, `CLK_TOP_ADSP_BUS`, and `ADSP_CLK_MAX`.
- Dependencies/integration: shared by the MT8186 core driver and clock implementation.
- Risks: enum order must match `adsp_clks[]` in the C file.
- Study notes: simple ABI between platform code and clock helper.

## `sources/bpf-next/sound/soc/sof/mediatek/mt8186/mt8186-loader.c`
- Purpose: MT8186 DSP boot/shutdown register sequence.
- Important symbols/configuration: `mt8186_sof_hifixdsp_boot_sequence()` stalls the core, enables mailbox IRQs, sets alternate boot vector, toggles reset, then releases `RUNSTALL`; `mt8186_sof_hifixdsp_shutdown()` re-stalls and reasserts reset.
- Dependencies/integration: called by `mt8186_run()` and suspend/remove paths in `mt8186.c`; relies on register layout from `mt8186.h`.
- Risks: sequence is timing-sensitive and assumes a 1us reset delay is sufficient; there is no verification that the core actually starts.
- Study notes: this is the platform-specific reset/boot micro-sequence under the generic SOF boot flow.

## `sources/bpf-next/sound/soc/sof/mediatek/mt8186/mt8186.c`
- Purpose: main SOF platform driver for MT8186 and MT8188.
- Important symbols/configuration: `platform_parse_resource()` resolves reserved DRAM plus `cfg/sram/sec/bus` MMIO resources; `adsp_memory_remap_init()` programs EMI remap registers; `mt8186_dsp_probe()` maps IRAM/DRAM, initializes clocks/SRAM/IPC child device, and fills `sdev->bar[]`; `sof_mt8186_ops` defines the platform `snd_sof_dsp_ops`; MT8188 reuses these ops with an alternate DAI table via `ops_init`.
- Dependencies/integration: plugs into the generic OF SOF path via `sof_of_probe`; depends on `mtk-adsp-common` for IPC bridge and PCM pointer helpers, Xtensa arch ops, and generic firmware memcpy loading.
- Risks: `get_window_offset()` returns the same mailbox offset for every window ID; probe assumes the child `mtk-adsp-ipc` driver is ready enough for `dev_get_drvdata()`; cleanup paths are manual and asymmetric.
- Study notes: this file is the best overview of how a MediaTek platform maps SOF abstractions onto actual resources, DAIs, and OF descriptors.

## `sources/bpf-next/sound/soc/sof/mediatek/mt8186/mt8186.h`
- Purpose: MT8186/MT8188 register, BAR, and memory-layout definitions.
- Important symbols/configuration: BAR indices are `DSP_REG_BAR`, `DSP_SECREG_BAR`, `DSP_BUSREG_BAR`; defines reset, debug, mailbox IRQ, clock, bus-remap, SRAM power, and mailbox offsets; `ADSP_ALTVECSEL_C0` intentionally sets both MT8186 and MT8188 bits.
- Dependencies/integration: consumed by clock, loader, and core platform code.
- Risks: constants are hardware ABI; comments note cross-SoC simplification by setting both altvec bits.
- Study notes: use this with `mt8186.c` and `mt8186-loader.c` to interpret platform MMIO programming.

## `sources/bpf-next/sound/soc/sof/mediatek/mt8195/Makefile`
- Purpose: build definition for MT8195 SOF support.
- Important symbols/configuration: aggregates `mt8195.o`, `mt8195-clk.o`, and `mt8195-loader.o`.
- Dependencies/integration: enabled by `CONFIG_SND_SOC_SOF_MT8195`.
- Risks: none.
- Study notes: same split as MT8186, so the platform structure is parallel.

## `sources/bpf-next/sound/soc/sof/mediatek/mt8195/mt8195-clk.c`
- Purpose: MT8195 DSP clock-tree setup and runtime gating.
- Important symbols/configuration: `adsp_clks[]` defines six clock handles; `mt8195_adsp_init_clock()` resolves them; `adsp_default_clk_init()` sets parent clocks and then enables/disables the functional clocks; public entrypoints are `adsp_clock_on()` and `adsp_clock_off()`.
- Dependencies/integration: uses `str_on_off()` for debug logs, `struct adsp_priv` clock storage, and MT8195 clock IDs from the header.
- Risks: clock parent programming is part of correctness, not just optimization; enable rollback is carefully staged but still assumes clock-provider names and topology are stable.
- Study notes: unlike MT8186, this platform explicitly re-parents clock muxes before enabling the DSP domain.

## `sources/bpf-next/sound/soc/sof/mediatek/mt8195/mt8195-clk.h`
- Purpose: MT8195 clock ID enum and public prototypes.
- Important symbols/configuration: `enum adsp_clk_id` defines the six clock handles used by `mt8195-clk.c`.
- Dependencies/integration: shared by the MT8195 platform driver and clock helper.
- Risks: array order in C must match enum values.
- Study notes: header is small but establishes the clock-tree contract.

## `sources/bpf-next/sound/soc/sof/mediatek/mt8195/mt8195-loader.c`
- Purpose: MT8195 DSP boot/shutdown register sequence.
- Important symbols/configuration: `sof_hifixdsp_boot_sequence()` writes `DSP_ALTRESETVEC`, asserts `RUNSTALL`, selects alt reset vector, toggles `DRESET/BRESET`, enables PDebug, then releases stall; `sof_hifixdsp_shutdown()` reverses into stalled/reset state.
- Dependencies/integration: invoked by `mt8195_run()` and suspend/remove flow in `mt8195.c`.
- Risks: the sequence is hard-coded to this DSP block and assumes the vendor-prescribed 1us delay is sufficient.
- Study notes: compare with MT8186 loader code to see how SoC-specific reset logic varies under the same SOF boot model.

## `sources/bpf-next/sound/soc/sof/mediatek/mt8195/mt8195.c`
- Purpose: main SOF platform driver for MT8195.
- Important symbols/configuration: `platform_parse_resource()` gets reserved DRAM plus `cfg` and `sram`; `adsp_sram_power_on()` and `adsp_memory_remap_init()` use ad hoc `ioremap()` of absolute system addresses; `mt8195_dsp_probe()` initializes clocks, powers SRAM, remaps DRAM, maps SRAM/DRAM, registers `mtk-adsp-ipc`, and fills `snd_sof_dsp_ops`; suspend polls `ADSP_PWAIT` before forcing reset.
- Dependencies/integration: OF SOF probe path, Xtensa arch ops, generic memcpy firmware load, and MTK common IPC/PCM helpers; machine descriptions cover Google boards and generic MT8195.
- Risks: SRAM power and EMI-map helpers remap absolute addresses every call instead of using pre-mapped bars; only `cfg` is stored as a BAR, unlike MT8186’s richer mapping; suspend warns and powers off anyway if idle polling times out.
- Study notes: this driver is parallel to MT8186 but less bar-centric and more direct in its register mapping style; the `ipc_timeout = 1000` descriptor override is notable.

## `sources/bpf-next/sound/soc/sof/mediatek/mt8195/mt8195.h`
- Purpose: MT8195 register and memory-layout definitions.
- Important symbols/configuration: defines DSP register block offsets, reset bits, debug registers, mailbox registers, SRAM power and EMI-map absolute addresses, mailbox offsets, DRAM remap constants, and suspend polling timeout values.
- Dependencies/integration: used across MT8195 clock, loader, and core driver files.
- Risks: mixes relative offsets and absolute physical addresses; correctness depends on those hardware constants matching the SoC integration.
- Study notes: essential reference when reading `mt8195.c` suspend/boot/remap code.

## `sources/bpf-next/sound/soc/sof/mediatek/mtk-adsp-common.c`
- Purpose: shared MediaTek helpers for panic dump, mailbox IPC bridging, BAR mapping, and PCM pointer handling.
- Important symbols/configuration: `mtk_adsp_dump()` reads oops/panic/stack and prints via `sof_print_oops_and_stack()`; `mtk_adsp_send_msg()` writes to host mailbox then kicks `mtk_adsp_ipc_send()`; reply/request callbacks bridge MTK IPC interrupts into generic SOF reply/RX handling; `mtk_adsp_stream_pcm_hw_params()` forces continuous position updates.
- Dependencies/integration: consumed by both MT8186 and MT8195 `snd_sof_dsp_ops`; depends on external `mtk-adsp-ipc` APIs and generic SOF mailbox/reply helpers.
- Risks: request handling infers panic state from `debug_box.offset + 4`; stream pointer fallback returns 0 on several failure cases, which is safe but not very diagnostic.
- Study notes: this is the thin adaptation layer between MediaTek mailbox transport and SOF core IPC expectations.

## `sources/bpf-next/sound/soc/sof/mediatek/mtk-adsp-common.h`
- Purpose: declarations for shared MediaTek SOF helpers.
- Important symbols/configuration: defines `EXCEPT_MAX_HDR_SIZE` and `MTK_ADSP_STACK_DUMP_SIZE`; declares dump, IPC, BAR-index, and PCM helper entrypoints.
- Dependencies/integration: included by MTK platform drivers and common source.
- Risks: constants encode expectations about panic header size and stack dump length.
- Study notes: small header, but it marks the common surface exposed to per-SoC drivers.

## `sources/bpf-next/sound/soc/sof/nocodec.c`
- Purpose: dummy ASoC machine/card driver that exposes SOF back-end DAIs without a real codec.
- Important symbols/configuration: global `sof_nocodec_card`; `sof_nocodec_bes_setup()` creates one BE `snd_soc_dai_link` per DAI driver using `snd_soc_dummy_dlc`; `sof_nocodec_probe()` pulls `mach_params` from `platform_data` and registers the card.
- Dependencies/integration: uses SOF DAI drivers produced by platform descriptors and `sof_pcm_dai_link_fixup()` for BE parameter fixing.
- Risks: card object is global and mutable, so this code assumes only trivial/single-instance usage; BE link naming and platform binding come from parent device identity.
- Study notes: useful to understand how SOF can run in topology/driver validation scenarios without codec-specific machine glue.

## `sources/bpf-next/sound/soc/sof/ops.c`
- Purpose: low-level register helper implementations and generic DSP panic handling.
- Important symbols/configuration: `snd_sof_pci_update_bits*` and `snd_sof_dsp_update_bits*` do locked read-modify-write; `snd_sof_dsp_update_bits_forced()` writes even if unchanged; `snd_sof_dsp_panic()` sets `dsp_oops_offset`, emits dumps, updates `fw_state`, and notifies tracing of firmware crashes.
- Dependencies/integration: companion implementation for the inline API in `ops.h`; used across platform and IPC code.
- Risks: `snd_sof_dsp_panic()` behavior differs for recoverable vs non-recoverable events and can permanently mark FW crashed; update helpers rely on platform `read/write` ops for ordering semantics.
- Study notes: this is the concrete backend for the SOF register abstraction.

## `sources/bpf-next/sound/soc/sof/ops.h`
- Purpose: central inline dispatch layer for SOF platform ops, register access, firmware loading, IPC, PCM hooks, machine hooks, and power-management helpers.
- Important symbols/configuration: `sof_ops(sdev)` resolves the platform vtable; nearly every SOF core call funnels through these wrappers; `snd_sof_dsp_read_poll_timeout` is an inline polling macro with debug logging; `snd_sof_dsp_set_power_state()` serializes with `power_state_access`.
- Dependencies/integration: included everywhere; bridges `snd_sof_dev` and `sof_dev_desc->ops`.
- Risks: many wrappers default to silent no-op or `0`, so missing platform hooks can fail open; `snd_sof_dsp_core_put()` decrements refcount before the `> 0` test, so misuse could underflow logically even if callers are expected to balance.
- Study notes: this header is the main abstraction map for the whole SOF core/platform boundary.

## `sources/bpf-next/sound/soc/sof/pcm.c`
- Purpose: ALSA PCM component implementation for SOF, handling open/close, hw_params/hw_free, prepare, trigger, pointer, topology load, and DMA buffer preallocation.
- Important symbols/configuration: `sof_pcm_hw_params()` boots DSP on demand, prepares widget lists, configures host DMA, and creates page tables; `sof_pcm_prepare()` finalizes widget setup and issues IPC-specific hw_params; `sof_pcm_trigger()` coordinates platform DMA triggers with IPC ordering; `sof_pcm_new()` preallocates SG buffers from topology caps.
- Dependencies/integration: heavily depends on `sof-audio.c` widget/pipeline walkers, IPC-specific `pcm_ops` and `tplg_ops`, PM boot helper `snd_sof_boot_dsp_firmware()`, and platform DMA callbacks from `ops.h`.
- Risks: repeated `hw_params()` and xrun recovery paths are complex; stop/pause ordering varies by IPC flavor; period elapsed is deferred to workqueue explicitly to avoid IPC timeout races from interrupt context.
- Study notes: this is the best place to study FE PCM lifecycle and how SOF coordinates ALSA, topology, platform DMA, and firmware IPC.

## `sources/bpf-next/sound/soc/sof/pm.c`
- Purpose: generic SOF firmware boot, system/runtime suspend, and resume orchestration.
- Important symbols/configuration: module param `on_demand_boot` can override descriptor policy; `snd_sof_boot_dsp_firmware()` loads firmware, runs it, resumes tracing, restores pipelines, and issues context-restore; `sof_suspend()` chooses target D-state, tears down pipelines, suspends tracing/clients, optionally sends `ctx_save`, and invokes platform suspend; `sof_resume()` powers hardware back up and either boots firmware or leaves it in `PREPARE` for on-demand boot.
- Dependencies/integration: interacts with IPC PM ops, topology ops, platform ops, tracing, client notifications, and stream state helpers from `sof-audio.c`.
- Risks: FW state transitions are subtle across D0 low-power vs D3 paths; suspend behavior differs for S0ix vs S3/S4/S5; errors in pipeline restore or context restore can leave hardware up but firmware partially reconstructed.
- Study notes: this file is the control-plane glue for nearly every suspend/resume corner case in the visible subset.

## `sources/bpf-next/sound/soc/sof/sof-acpi-dev.c`
- Purpose: ACPI-facing SOF probe/remove and PM bootstrap.
- Important symbols/configuration: deprecated module params `fw_path` and `tplg_path` still populate `ipc_file_profile_base`; `sof_acpi_debug` bit `SOF_ACPI_DISABLE_PM_RUNTIME` suppresses runtime PM enablement; `sof_acpi_probe()` builds `snd_sof_pdata` and calls `snd_sof_device_probe()`.
- Dependencies/integration: uses exported PM ops `sof_acpi_pm` and generic SOF device probe/remove helpers; includes Intel ACPI-related headers but the visible logic is generic.
- Risks: runtime PM policy can be globally disabled by module param; descriptor must provide valid ops or probe fails immediately.
- Study notes: thin wrapper, but it shows how transport-neutral SOF core gets instantiated on ACPI platforms.

## `sources/bpf-next/sound/soc/sof/sof-acpi-dev.h`
- Purpose: declarations for ACPI SOF PM ops and probe/remove helpers.
- Important symbols/configuration: exports `sof_acpi_pm`, `sof_acpi_probe()`, and `sof_acpi_remove()`.
- Dependencies/integration: included by ACPI platform drivers.
- Risks: none.
- Study notes: header is intentionally minimal.

## `sources/bpf-next/sound/soc/sof/sof-audio.c`
- Purpose: topology runtime engine for widgets, routes, pipelines, and lookup helpers.
- Important symbols/configuration: `is_aggregated_dai()` skips synthetic DAI instances with nonzero numeric suffixes; `sof_widget_setup()`/`sof_widget_free()` manage use counts, core refs, DAI config, and pipeline-complete state; `sof_route_setup()` and `sof_setup_pipeline_connections()` program inter-widget links; `sof_widget_list_prepare/setup/free/unprepare()` are the main PCM-facing lifecycle helpers.
- Dependencies/integration: consumed directly by `pcm.c`; depends on IPC-specific topology ops, DAPM graph traversal, and DSP core get/put wrappers from `ops.h`.
- Risks: recursive traversal and error unwinding are intricate; routing behavior depends on pipeline direction metadata; aggregated-DAI detection is naming-convention-based rather than schema-driven.
- Study notes: this file explains how SOF turns ASoC topology/DAPM objects into firmware widget instances and route IPCs.

## `sources/bpf-next/sound/soc/sof/sof-audio.h`
- Purpose: main SOF audio/topology data model and IPC callback interface definitions.
- Important symbols/configuration: defines `struct sof_ipc_pcm_ops`, `struct sof_ipc_tplg_ops`, widget/control/PCM/pipeline/route structs, token enums, DAI helper constants, and common helpers/macros like `WIDGET_IS_DAI()` and `SOF_WIDGET_MAX_NUM_PINS`.
- Dependencies/integration: shared across PCM, topology, IPC3/IPC4-specific code, and client/probe helpers.
- Risks: many invariants are implicit in comments, especially widget pin limits, flex-array layout, pipeline use-counting, and lock expectations around `use_count`.
- Study notes: read this before following `pcm.c` or `sof-audio.c`; it provides the vocabulary for nearly all higher-level SOF audio code.

## `sources/bpf-next/sound/soc/sof/sof-client-ipc-flood-test.c`
- Purpose: auxiliary SOF client driver exposing debugfs-triggered IPC flood/performance tests.
- Important symbols/configuration: debugfs files `ipc_flood_count` and `ipc_flood_duration_ms`; `sof_debug_ipc_flood_test()` repeatedly sends `SOF_IPC_TEST_IPC_FLOOD` no-reply IPCs and records average/min/max round-trip times; test sizes are capped by `MAX_IPC_FLOOD_DURATION_MS` and `MAX_IPC_FLOOD_COUNT`.
- Dependencies/integration: uses `sof_client_*` helpers, runtime PM, auxiliary bus, and a per-client debugfs root; creates compatibility symlinks for instance 0.
- Risks: this intentionally stresses firmware/transport; measured timings include host-side overhead and PM/driver effects, not just DSP execution time.
- Study notes: good reference for how the SOF client auxiliary framework boots the DSP and transacts IPC without going through the main PCM/control paths.

## `sources/bpf-next/sound/soc/sof/sof-client-ipc-kernel-injector.c`
- Purpose: auxiliary debug tool for injecting a raw inbound IPC message into the kernel-side SOF client path.
- Important symbols/configuration: debugfs file `kernel_ipc_msg_inject`; write path copies raw bytes into `kernel_buffer`, resumes/boots DSP, then calls `sof_client_ipc_rx_message()`.
- Dependencies/integration: SOF client auxiliary framework, runtime PM, and max-payload sizing from `sof_client_get_ipc_max_payload_size()`.
- Risks: this bypasses normal transport validation and can intentionally drive unusual RX-side code paths; there is no result readback.
- Study notes: this is a fault-injection and test harness, not production control logic.

## `sources/bpf-next/sound/soc/sof/sof-client-ipc-msg-injector.c`
- Purpose: auxiliary debug tool for injecting outbound IPC requests and reading raw replies.
- Important symbols/configuration: debugfs file `ipc_msg_inject`; IPC3 uses generic raw message buffers; IPC4 uses `struct sof_ipc4_msg` with separate header and payload handling in custom read/write callbacks; send path goes through `sof_client_ipc_tx_message()`.
- Dependencies/integration: runtime PM, SOF client boot helper, IPC type discovery, and max payload sizing from the client framework.
- Risks: userspace must supply ABI-correct raw messages; IPC4 readback only appends payload for `MOD_LARGE_CONFIG_GET`; malformed inputs can stress firmware and host unmarshalling paths.
- Study notes: useful for understanding the practical ABI differences between SOF IPC3 and IPC4 from a tooling perspective.

## `sources/bpf-next/sound/soc/sof/sof-client-probes-ipc3.c`
- Purpose: IPC3 implementation of the SOF client probe API.
- Important symbols/configuration: packed IPC3 structs for probe init/info/add/remove; `ipc3_probes_init()` sends `SOF_IPC_PROBE_INIT` with extractor stream tag and buffer size; `ipc3_probes_points_info()` only supports `PROBES_INFO_ACTIVE_PROBES`; `ipc3_probe_ops` exports the ops table.
- Dependencies/integration: called through the SOF client probe layer; relies on `sof_client_ipc_tx_message*()` helpers and IPC3 command encodings from `sound/sof/header.h`.
- Risks: no semantic validation of descriptors beyond allocation and copy; INIT/DEINIT and point add/remove lifetime rules are documented in comments but enforced by caller/firmware.
- Study notes: this is a clear example of the older fixed-struct IPC3 style.

## `sources/bpf-next/sound/soc/sof/sof-client-probes-ipc4.c`
- Purpose: IPC4 implementation of the SOF client probe API.
- Important symbols/configuration: hard-coded probe-module UUID lookup in `sof_ipc4_probe_get_module_info()`; `ipc4_probes_init()/deinit()` send module instance create/delete IPCs; point enumeration and connect/disconnect are expressed as IPC4 large-config set/get operations using `SOF_IPC4_PROBE_*` parameter IDs; `ipc4_probe_ops` exports the ops table.
- Dependencies/integration: depends on IPC4 header macros, `ipc4-priv.h`, `sof_client_ipc4_find_module()`, `sof_client_ipc_set_get_data()`, and widget lookup helpers for human-readable probe-point printing.
- Risks: hard-coded UUID and DMA-type encoding are firmware ABI assumptions; returned point counts are trusted enough to drive host allocations/copies; uses `INVALID_PIPELINE_ID` sentinel instead of a real pipeline.
- Study notes: this file shows the more dynamic, module/param-ID-centric IPC4 control model contrasted with the fixed-message IPC3 probe implementation.
