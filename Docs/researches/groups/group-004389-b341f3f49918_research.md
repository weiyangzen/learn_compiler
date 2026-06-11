## `sources/bpf-next/sound/soc/sof/intel/hda-mlink.c`
- Purpose/Integration: Implements SOF-facing management for HDA multi-link and alternate links behind `CONFIG_SND_SOC_SOF_HDA_MLINK`: link enumeration, sublink power sequencing, interrupt/sync/offload control, SoundWire-specific helpers, and mic-privacy state handling. It populates `bus->hlink_list` via `hda_bus_ml_init()` and exports the EML API used by newer ACE/LNL/NVL SoundWire paths.
- Key symbols/deps/risks/study notes: `struct hdac_ext2_link` extends `hdac_ext_link` with alternate-link metadata, per-sublink refcounts, register base offsets, mutex, and `mic_privacy_mask`; `hdaml_lnk_enum()` decodes `LCAP/LEPTR`; power helpers poll `LCTL` CPA/SPA bits; sync helpers operate on `LSYNC`; SoundWire helpers expose `LSDIID` and `PCMSyCM` mapping. Risks: unsupported `LEPTR` IDs fail probe, refcount underflow is not guarded, unlocked APIs rely on external locking discipline, and mic-privacy mask validation uses `__fls(mask) > slcount`, which is easy to misread when auditing off-by-one behavior.

## `sources/bpf-next/sound/soc/sof/intel/hda-pcm.c`
- Purpose/Integration: ALSA PCM frontend for Intel HDA SOF streams: translates hw_params into HDA stream format, allocates/configures host DMA via `hda_dsp_stream_hw_params()`, advertises/filters runtime capabilities, and bridges trigger/pointer/ack/close to the lower stream layer.
- Key symbols/deps/risks/study notes: `hda_dsp_get_mult_div()` and `hda_dsp_get_bits()` encode `SDnFMT`; module params `always_enable_dmi_l1`, `disable_rewinds`, and `force_pause_support` alter runtime flags and SPIB usage; `hda_dsp_pcm_open()` adds alignment, period-count, format, and period-time constraints based on chip generation and SOF PCM metadata. Risks: unknown sample rates/widths silently fall back, rewind disabling changes userspace behavior, pointer source switches between IPC and hardware position, and period-time constraints depend on firmware-reported burst metadata.

## `sources/bpf-next/sound/soc/sof/intel/hda-probes.c`
- Purpose/Integration: Registers an SOF client named `hda-probes` that reuses HDA DMA streams for compressed probe capture/control rather than standard ALSA PCM streams.
- Key symbols/deps/risks/study notes: `hda_probes_compr_startup()/shutdown()` lease/release `hdac_ext_stream`s through `hda_dsp_stream_get/put`; `set_params()` hardcodes S32 LE bit depth and programs `format_val/bufsize/period_bytes`; `trigger()` and `pointer()` forward to shared HDA stream logic and compressed timestamps. Risks: assumes compressed runtime DMA buffer is valid, defaults to 32-bit samples because compressed params omit bit depth, and uses `dai->driver->capture.rates` for timestamp rate reporting, so mismatch in DAI descriptors would surface here.

## `sources/bpf-next/sound/soc/sof/intel/hda-sdw-bpt.c`
- Purpose/Integration: Adds HDA DMA helpers for SoundWire BPT/BRA transfers, including paired TX/RX stream setup, chain-DMA IPC4 orchestration, SoundWire `PCMSyCM` channel mapping, async start, completion wait, and teardown.
- Key symbols/deps/risks/study notes: `chain_dma_trigger()` emits `SOF_IPC4_GLB_CHAIN_DMA` messages; `hda_sdw_bpt_dma_prepare()` may boot DSP on demand, prepares CL-format streams through `hda_data_stream_prepare()`, decouples host/link DMA when DSP is active, and programs link stream IDs for playback; `hda_sdw_bpt_get_buf_size_alignment()` derives alignment from bandwidth, 192 kHz, 32-bit slots, and FIFO alignment. Risks: IPC4-only chain DMA support, open/close has multi-step rollback paths, TX/RX mapping assumes PDI0/PDI1, and completion wait logic depends on IOC and DMA position reaching zero within a generous but finite timeout.

## `sources/bpf-next/sound/soc/sof/intel/hda-stream.c`
- Purpose/Integration: Core HDA DMA stream engine shared by PCM, probes, trace, firmware/code-loader, and BPT paths: stream allocation, BDL construction, hw_params programming, start/stop/reset, IRQ servicing, position reporting, and generic data-stream prepare/cleanup.
- Key symbols/deps/risks/study notes: `hda_dsp_stream_setup_bdl()` and `hda_setup_bdle()` split SG buffers with optional 4K alignment and IOC policy; `_hda_dsp_stream_get/put()` manage `opened`, pair/link locking, and DMI L1 gating; `hda_dsp_stream_hw_params()` programs decoupling, reset, `SD_FORMAT`, `LVI`, BDLs, posbuf, interrupts, and playback FIFO size; threaded IRQ path signals ALSA periods, compressed fragment elapsed, or `completion` for non-audio transfers. Risks: stream ownership is stateful and concurrency-sensitive, pair mode changes release semantics, position-quirk selection materially changes pointer accuracy, and cleanup does not reset all software fields unless caller follows normal prepare/free lifecycle.

## `sources/bpf-next/sound/soc/sof/intel/hda-trace.c`
- Purpose/Integration: Minimal wrapper that reserves one capture DMA stream for firmware DMA trace, prepares it with standard HDA stream programming, exposes stream tag to firmware, and triggers/releases it.
- Key symbols/deps/risks/study notes: `hda_dsp_trace_init()` grabs a capture stream with `SOF_HDA_STREAM_DMI_L1_COMPATIBLE`, stores it in `sof_intel_hda_dev::dtrace_stream`, and fills `sof_ipc_dma_trace_params_ext::stream_tag`; `hda_dsp_trace_prepare()` just sets `period_bytes=0`, `bufsize`, and delegates to `hda_dsp_stream_hw_params()`. Risks: only one reserved trace stream is tracked, release does not undo stream programming beyond `stream_put`, and failures must unwind both reserved stream state and IPC-visible tag.

## `sources/bpf-next/sound/soc/sof/intel/hda.c`
- Purpose/Integration: Main Intel HDA SOF platform glue: BAR mapping, bus/controller init, capability scan, IRQ top-half/thread, SoundWire probe/startup/teardown, machine-driver selection, NHLT-driven topology fixups, probe/remove lifecycle, and client registration.
- Key symbols/deps/risks/study notes: major entry points are `hda_dsp_probe_early()`, `hda_dsp_probe()`, `hda_dsp_remove()`, `hda_machine_select()`, and `hda_pci_intel_probe()`; SoundWire handling splits legacy/common vs ACE2+ extended-link cases and reuses multi-link helpers; topology naming is dynamically patched from DMIC count, SSP mask, BT mask, amp/codec type, and module overrides. Risks: probe/remove is deeply stateful with many partial-unwind branches, behavior changes heavily with Kconfig and `dspless_mode_selected`, dynamic topology filename mutation is easy to break when adding quirks, and generic machine selection deliberately disables SoundWire startup when external HDA codecs are present.

## `sources/bpf-next/sound/soc/sof/intel/hda.h`
- Purpose/Integration: Central ABI/header for Intel SOF HDA support: register definitions, DMA/IPC constants, stream/core/platform structures, feature flags, and cross-file function prototypes.
- Key symbols/deps/risks/study notes: key data types are `struct sof_intel_hda_dev`, `struct sof_intel_hda_stream`, `struct sof_intel_dsp_bdl`, and `struct hda_dai_widget_dma_ops`; macros define HDA BAR indices, stream register offsets, ROM/IPC states, quirk enums, and many platform register layouts. Study this file first when tracing control/data flow; risk is mostly maintenance-related because many platform files depend on these shared constants and inline helpers.

## `sources/bpf-next/sound/soc/sof/intel/icl.c`
- Purpose/Integration: Ice Lake platform specialization layered on the common HDA code, especially IPC3/IPC4 ops selection, debug map registration, ICCMAX firmware boot, and post-firmware HPRO core handling.
- Key symbols/deps/risks/study notes: `sof_icl_ops_init()` clones `sof_hda_common_ops` then selects `cnl_*` IPC handlers for IPC3 or IPC4, allocates `sof_ipc4_fw_data` when needed, and installs `icl_dsp_post_fw_run()`; `icl_dsp_post_fw_run()` powers/stalls core 3 when HPRO is enabled; `icl_chip_info` wires ICL-specific register layout and SoundWire callbacks. Risks: core-3 stall/power sequencing is generation-specific and easy to regress, and IPC flavor changes `sdev->private` shape and boot path.

## `sources/bpf-next/sound/soc/sof/intel/lnl.c`
- Purpose/Integration: Lunar Lake specialization on top of Meteor Lake-style ACE IPC4 support, mainly enabling HDA multi-link offload for DMIC/SSP alternate links and switching SoundWire IRQ/wake handling to extended-link logic.
- Key symbols/deps/risks/study notes: `hdac_bus_offload_dmic_ssp()` toggles EML offload on Intel SSP/DMIC links; probe/resume/runtime-resume wrappers call generic HDA routines then re-enable offload; `lnl_dsp_check_sdw_irq()` uses `hdac_bus_eml_check_interrupt()`, and `lnl_sdw_check_wakeen_irq()` interprets global HDA `STATESTS`. Risks: offload enablement is treated as required post-probe/resume state, so failures can degrade DMIC/SSP setup; ACE2+ assumptions are baked into `lnl_chip_info`.

## `sources/bpf-next/sound/soc/sof/intel/lnl.h`
- Purpose/Integration: Small header for Lunar Lake-specific status register offsets and exported helpers used by later generations such as Nova Lake.
- Key symbols/deps/risks/study notes: Defines `LNL_DSP_REG_HFDSC/HFDEC` and prototypes `sof_lnl_set_ops()`, `lnl_dsp_check_sdw_irq()`, `lnl_dsp_disable_interrupts()`, and `lnl_sdw_check_wakeen_irq()`. Low risk by itself; mostly a dependency surface for cross-generation reuse.

## `sources/bpf-next/sound/soc/sof/intel/mtl.c`
- Purpose/Integration: Meteor Lake ACE IPC4 implementation: host/DSP IPC handshake, interrupt enable/disable, DSP subsystem power-up/down, ROM boot sequencing, post-firmware SoundWire enablement, debug dump, and shared op-setup used by MTL-derived platforms.
- Key symbols/deps/risks/study notes: `mtl_ipc_send_msg()` supports delayed transmit when the channel is busy; `mtl_enable_interrupts()` and `mtl_enable_sdw_irq()` program ACE interrupt fabric; `mtl_dsp_pre_fw_run()/mtl_dsp_cl_init()` power the subsystem and drive ROM purge/boot; `sof_mtl_set_ops()` builds the IPC4 ops table and allocates `sof_ipc4_fw_data`; `mtl_chip_info`/`arl_s_chip_info` define generation descriptors. Risks: IPC handling depends on precise busy/done masking semantics, primary-core power ownership is host-only and special-cased, and boot error handling relies on register polls plus debug dumps after repeated failures.

## `sources/bpf-next/sound/soc/sof/intel/mtl.h`
- Purpose/Integration: Meteor Lake / ACE register map and helper prototypes shared by MTL, PTL, LNL, and NVL code.
- Key symbols/deps/risks/study notes: Defines subsystem power, interrupt fabric, IPC doorbell, mailbox, ROM-status, and primary-core control registers plus many ROM state codes; exports `mtl_*` interrupt/power/boot/op-setup helpers. Study notes: this is the register-reference companion to `mtl.c`; any ACE-generation bring-up audit will bounce between these two files.

## `sources/bpf-next/sound/soc/sof/intel/nvl.c`
- Purpose/Integration: Nova Lake specialization that largely reuses Panther Lake ops while selecting Lunar Lake-style extended SoundWire handling and ACE4 descriptors.
- Key symbols/deps/risks/study notes: `sof_nvl_set_ops()` delegates entirely to `sof_ptl_set_ops()`; `nvl_chip_info` and `nvl_s_chip_info` mostly mirror PTL/LNL/MTL building blocks but set `hw_ip_version = SOF_INTEL_ACE_4_0` and use `lnl_*` IRQ helpers. Risks: almost all behavior is inherited, so correctness depends on cross-generation compatibility of reused PTL ops and LNL SoundWire interrupt logic.

## `sources/bpf-next/sound/soc/sof/intel/nvl.h`
- Purpose/Integration: Tiny header declaring the Nova Lake ops-setup entry point.
- Key symbols/deps/risks/study notes: Only exports `sof_nvl_set_ops()`. Low direct risk; its importance is as a platform-specific include for PCI glue.

## `sources/bpf-next/sound/soc/sof/intel/pci-apl.c`
- Purpose/Integration: PCI binding table for Apollo Lake / Gemini Lake HDA SOF devices, mapping PCI IDs to `sof_dev_desc` instances and the generic `hda_pci_intel_probe()` entry.
- Key symbols/deps/risks/study notes: `bxt_desc` and `glk_desc` define supported IPC versions, firmware/library/topology paths, nocodec topology names, and op-init hooks (`sof_apl_ops_init`, `hda_ops_free`). Risks are mostly configuration drift: wrong filenames, machine tables, or chip descriptors break platform selection rather than runtime HDA logic.

## `sources/bpf-next/sound/soc/sof/intel/pci-cnl.c`
- Purpose/Integration: Cannon Lake / Coffee Lake / Comet Lake PCI glue, selecting CNL-family machine tables and common HDA probe path.
- Key symbols/deps/risks/study notes: `cnl_desc`, `cfl_desc`, and `cml_desc` differ mostly in ACPI machine arrays and default firmware filenames while sharing `cnl_chip_info` and `sof_cnl_ops_init`; `alt_machines` include SoundWire-specific tables. Study note: this file is mostly platform packaging around the common HDA core.

## `sources/bpf-next/sound/soc/sof/intel/pci-icl.c`
- Purpose/Integration: PCI glue for Ice Lake and Jasper Lake/N platforms, wiring PCI IDs to `icl_chip_info` or `jsl_chip_info` with appropriate machine tables and firmware paths.
- Key symbols/deps/risks/study notes: `icl_desc` uses `sof_icl_ops`; `jsl_desc` reuses `sof_cnl_ops`; both allow IPC3 and IPC4 and dspless mode. Risk is descriptor mismatch across near-family SKUs because the runtime behavior is chosen here before any HDA bring-up begins.

## `sources/bpf-next/sound/soc/sof/intel/pci-lnl.c`
- Purpose/Integration: PCI binding for Lunar Lake, exposing an IPC4-only, on-demand-boot-capable `sof_dev_desc` and a local `sof_lnl_ops` initialized through `sof_lnl_set_ops()`.
- Key symbols/deps/risks/study notes: `lnl_desc` sets `chip_info = &lnl_chip_info`, `on_demand_dsp_boot = true`, IPC4-only firmware/lib/tplg paths, and nocodec topology; probe/remove go through generic PCI SOF entrypoints. Study note: contrasts with older PCI files by relying on the newer ACE/LNL op-construction path instead of static ops structures.

## `sources/bpf-next/sound/soc/sof/intel/pci-mtl.c`
- Purpose/Integration: PCI glue for Meteor Lake and Arrow Lake variants, all IPC4-only, using `sof_mtl_set_ops()` to populate a shared ops table.
- Key symbols/deps/risks/study notes: `mtl_desc`, `arl_desc`, and `arl_s_desc` differ in machine arrays, chip descriptors, and firmware/lib filenames; all retain dspless support and common topology path conventions. Risk is platform-description skew, especially because `arl_desc` points to `mtl_chip_info` while `arl_s_desc` uses `arl_s_chip_info`.

## `sources/bpf-next/sound/soc/sof/intel/pci-nvl.c`
- Purpose/Integration: PCI glue for Nova Lake variants, IPC4-only and on-demand-boot capable, using `sof_nvl_set_ops()` and `nvl_*_chip_info`.
- Key symbols/deps/risks/study notes: `nvl_desc` and `nvl_s_desc` primarily differ in chip descriptor and firmware/lib filenames; both reuse generic `hda_pci_intel_probe()` and `sof_pci_remove/shutdown`. Low algorithmic risk; errors here mostly manifest as wrong platform assets or wrong chip descriptor selection.

## `sources/bpf-next/sound/soc/sof/intel/pci-ptl.c`
- Purpose/Integration: Panther Lake / Wildcat Lake PCI binding layer for IPC4-only HDA SOF devices using PTL-family ops.
- Key symbols/deps/risks/study notes: `ptl_desc` and `wcl_desc` define platform-specific firmware/lib filenames while sharing ACPI machine tables, on-demand boot, and `sof_ptl_ops_init()`. Study note: structurally identical to newer PCI descriptors, reflecting that most complexity has moved into shared platform ops.

## `sources/bpf-next/sound/soc/sof/intel/pci-skl.c`
- Purpose/Integration: PCI binding for Skylake/Kabylake-class HDA SOF devices, notably IPC4-only in this visible code and still dspless-capable.
- Key symbols/deps/risks/study notes: `skl_desc` and `kbl_desc` differ in machine tables and default firmware path/filename; both use `sof_skl_ops_init` and `hda_ops_free`. Risk is mostly legacy-platform compatibility because older families often carry the most quirks while this file itself is thin configuration glue.
