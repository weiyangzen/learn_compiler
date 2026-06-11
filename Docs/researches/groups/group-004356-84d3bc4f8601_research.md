## `sources/bpf-next/sound/soc/generic/audio-graph-card2-custom-sample.c`
- Purpose: sample platform driver showing how to wrap `audio-graph-card2` with custom private state, parse hooks, and custom DAI ops without reimplementing the core graph parser.
- Important symbols: `struct custom_priv` embeds `struct simple_util_priv`; `simple_to_custom()` recovers the outer container; `custom_hooks` wires `hook_pre`, `hook_post`, and per-link customizers; `custom_ops` overrides `.startup` while reusing `simple_util_*` helpers.
- Dependencies: built on `sound/graph_card.h` APIs such as `audio_graph2_parse_of()`, `audio_graph2_link_normal/dpcm/c2c()`, `graph_util_card_probe()`, and `simple_util_remove()`. Device binding is `compatible = "audio-graph-card2-custom-sample"`.
- Integration role: `custom_probe()` allocates the composite private object, sets `snd_card.name`, installs custom ops, and hands control to the generic parser. `custom_hook_post()` replaces `card->probe` so jack/init behavior runs through `custom_card_probe()`.
- Risks: this is example code, not feature-complete logic. The sample mutates only `custom_params` and logs hooks; real drivers must ensure hook ordering, link mutation, and card probe overrides stay consistent with generic parser expectations.
- Study notes: use this as the minimal extension template for board-specific graph-card2 behavior; the real work happens in the generic helpers it delegates to.

## `sources/bpf-next/sound/soc/generic/audio-graph-card2.c`
- Purpose: generic ASoC machine driver/parser for DT-described audio graph topologies, covering normal CPU<->Codec links, DPCM FE/BE split graphs, codec-to-codec paths, and multi-CPU/multi-codec fanout.
- Important symbols: `enum graph_type`; `__graph_get_type()`/`graph_get_type()` classify DT links; `graph_parse_node*()` populate `snd_soc_dai_link_component` and `simple_util_dai`; `graph_link_init()` derives `dai_fmt`, trigger order, `mclk-fs`, direction flags, ops/init callbacks; `audio_graph2_link_normal/dpcm/c2c()` build one logical link each; `audio_graph2_parse_of()` is the main entry.
- Dependencies: heavily coupled to `simple-card-utils`/`graph_card` helpers for DAI parsing, TDM/clock parsing, card registration, widget/routing parsing, and DPCM fixups. Uses OF graph traversal and ASoC core structures (`snd_soc_card`, `snd_soc_dai_link`, codec confs, aux devs).
- Integration role: this is the reusable machine-driver backend registered as `audio-graph-card2`; custom drivers can call `audio_graph2_parse_of()` with `graph2_custom_hooks` to alter pre/post parse behavior or link construction.
- Risks: DT interpretation is subtle. Multi-link traversal relies on port numbering and remote-endpoint structure; malformed overlays or inconsistent N:M multi graphs can produce invalid `ch_maps` or link counts. `graph_link_init()` repeatedly overwrites properties from progressively broader nodes, so “last writer wins” semantics matter.
- Study notes: the file is organized in two passes. First pass counts links/components (`graph_count*` + `simple_util_init_priv()`), second pass resolves/links/populates. Understanding this allocation-before-parse pattern is key to reading the generic ASoC card drivers.

## `sources/bpf-next/sound/soc/generic/simple-card-utils.c`
- Purpose: shared utility layer for generic ASoC machine drivers, encapsulating DT parsing, runtime clock/TDM setup, conversion fixups, jack wiring, allocation of link/component arrays, and graph/simple-card helper routines.
- Important symbols: `simple_util_parse_convert()` and `simple_util_is_convert_required()` for `convert-*`; `simple_util_parse_clk()` and startup/shutdown/hw_params paths for sysclk management; `simple_util_parse_tdm_width_map()` and `simple_set_tdm()` for slot-width remapping; `simple_util_init_priv()` for bulk allocation/layout of links, dais, components, and codec confs; `graph_util_parse_dai()` and trigger/direction helpers bridge OF graph endpoints to ASoC DAI components.
- Dependencies: depends on DT/OF graph helpers, clock framework, GPIO/jack APIs, and ASoC core. Exports many symbols used by `simple-card.c` and `audio-graph-card2.c`.
- Integration role: this is the glue that lets lightweight machine drivers focus on topology parsing while reusing consistent buffer, clock, link-name, routing, widget, and jack logic.
- Risks: several behaviors are policy-heavy. Fixed-sysclk validation can reject inconsistent endpoints; `simple_util_init_priv()` assumes correct precomputed counts; DPCM dummy CPU/Codec setup is implicit and easy to misunderstand; clock programming happens both at init and `hw_params`, so sequencing with codec/CPU drivers matters.
- Study notes: `simple_util_init_priv()` is the memory-layout centerpiece. It translates abstract `link_info` counts into the contiguous arrays later indexed by helpers like `simple_priv_to_link()` and `runtime_simple_priv_to_props()`.

## `sources/bpf-next/sound/soc/generic/simple-card.c`
- Purpose: classic DT-driven “simple-audio-card” machine driver supporting both ordinary CPU-Codec links and optional DPCM decomposition for topologies with multiple CPUs or conversion requirements.
- Important symbols: `simple_parse_dai()`/`simple_parse_platform()` resolve `sound-dai` phandles; `simple_dai_link_of()` builds normal links; `simple_dai_link_of_dpcm()` builds FE and BE halves with dummy counterparts; `simple_for_each_link()` does the two-phase CPU-first/Codec-second traversal; `simple_parse_of()` handles widgets/routing/pin-switches/card name/additional devices; `simple_probe()` supports both OF and legacy platform-data flows.
- Dependencies: consumes the shared helpers in `simple-card-utils.c`; depends on `simple-audio-card` / `simple-scu-audio-card` DT conventions, ASoC core registration, and optionally platform child population under `simple-audio-card,additional-devs`.
- Integration role: generic board driver for simple ASoC bindings. It converts a compact DT description into fully formed `snd_soc_card` links and registers the card.
- Risks: DPCM auto-selection is heuristic: if the topology has more than two child nodes or any `convert-*` property and the compatible selected `DPCM_SELECTABLE`, the parser splits into FE/BE links. That can surprise readers expecting purely structural parsing.
- Study notes: compare `simple_get_dais_count()` with `simple_parse_of()`. Like graph-card2, this driver first computes counts, allocates once via `simple_util_init_priv()`, then reparses to fill arrays.

## `sources/bpf-next/sound/soc/generic/test-component.c`
- Purpose: synthetic ASoC CPU/codec component used to exercise generic machine drivers and DT audio-graph/simple-card parsing without real hardware.
- Important symbols: `struct test_adata` selects CPU vs codec and verbose component/DAI callbacks through OF match data; `test_ops`/`test_verbose_ops` advertise `auto_selectable_formats` and optional verbose lifecycle hooks; `test_component_trigger()` plus delayed work emulates period elapsed events; probe dynamically creates one DAI per OF graph port.
- Dependencies: relies on OF graph port counting, generic ASoC component/DAI registration, managed PCM buffers, and DAPM widgets `IN`/`OUT`. Compatible strings distinguish verbosity and role, e.g. `test-cpu-verbose`, `test-codec-verbose-dai`.
- Integration role: test harness component for the generic sound/soc/generic drivers, especially the auto-selected format and graph traversal paths referenced in `audio-graph-card2.c` comments.
- Risks: behavior is intentionally fake. The pointer callback uses a static process-wide counter, delayed work fires indefinitely after start until stop, and many callbacks only log; this is suitable for parser/integration testing, not for validating real timing or concurrency.
- Study notes: the dynamic DAI naming (`node->name.N`, `DAI%d Playback/Capture`) helps reveal how machine drivers derive link names and route strings from component-exposed stream names.

## `sources/bpf-next/sound/soc/google/Kconfig`
- Purpose: Kconfig entry point for Google SoC audio drivers in this subtree.
- Important symbols/configuration: defines `CONFIG_SND_SOC_CHV3_I2S` as a tristate for “Google Chameleon v3 I2S device”.
- Dependencies: no extra `select` or `depends on` clauses here, so enablement is straightforward and delegated to compilation/runtime dependencies inside the driver.
- Integration role: exposes the single Google audio driver in this subset to kernel configuration menus.
- Risks: minimal; no guarding dependencies means build-time issues would be caught by the source itself or Kbuild resolution.
- Study notes: this subtree is intentionally small; `Makefile` shows `chv3-i2s.c` is the only implementation behind this menu.

## `sources/bpf-next/sound/soc/google/Makefile`
- Purpose: Kbuild mapping for the Google audio subtree.
- Important symbols/configuration: `obj-$(CONFIG_SND_SOC_CHV3_I2S) += chv3-i2s.o`.
- Dependencies: ties directly to `CONFIG_SND_SOC_CHV3_I2S` from the sibling `Kconfig`.
- Integration role: single-module build hook for the Chameleon v3 I2S platform driver.
- Risks: none beyond ordinary config/object coupling.
- Study notes: useful as the confirmation that the Google subtree currently exposes one platform component only.

## `sources/bpf-next/sound/soc/google/chv3-i2s.c`
- Purpose: platform+component driver for the Google Chameleon v3 I2S block, implementing PCM buffer management, register programming, IRQ-driven period signaling, and a custom `.ack`-based producer/consumer synchronization model.
- Important symbols: MMIO register offsets define separate RX/TX ring buffers; `struct chv3_i2s_dev` keeps both BARs, substream pointers, and `tx_bytes_to_fetch`; `chv3_dma_pointer()` intentionally reports playback one frame behind; `chv3_dma_ack()` writes consumer/producer indices from ALSA appl_ptr; `chv3_i2s_isr()` reads/clears IRQ bits and calls `snd_pcm_period_elapsed()`.
- Dependencies: uses the ASoC component driver model with CPU DAI registration, DMA buffer allocation via `snd_dma_alloc_pages`, MMIO resources 0/1, and one platform IRQ. DT binding is `google,chv3-i2s`.
- Integration role: combines transport and PCM engine logic in one CPU-side ASoC component for Chameleon v3; machine drivers can bind to the single DAI named `chv3-i2s`.
- Risks: correctness depends on ring-buffer invariants. The playback “lie” in `pointer()` is deliberate to avoid full-buffer busy wait; any consumer interpreting exact hardware position could be confused. ISR assumes substream pointers are valid when IRQ bits fire.
- Study notes: this file is worth reading alongside ALSA appl_ptr/hw_ptr semantics. The comments explain why `.ack` is used as the reliable software-to-hardware pointer handoff.

## `sources/bpf-next/sound/soc/hisilicon/Kconfig`
- Purpose: Kconfig menu for Hisilicon audio support in this subset.
- Important symbols/configuration: `CONFIG_SND_I2S_HI6210_I2S` enables the HI6210 I2S controller and selects `SND_SOC_GENERIC_DMAENGINE_PCM`.
- Dependencies: no architecture gate here; dependency is mainly the selected generic DMAengine PCM layer.
- Integration role: exposes the HI6210 CPU DAI driver.
- Risks: sparse help/dependency text means capability limits are documented mostly in the source.
- Study notes: pairing with the Makefile confirms the subtree is a single-driver target.

## `sources/bpf-next/sound/soc/hisilicon/Makefile`
- Purpose: Kbuild mapping for Hisilicon audio objects.
- Important symbols/configuration: `obj-$(CONFIG_SND_I2S_HI6210_I2S) += hi6210-i2s.o`.
- Dependencies: directly keyed off `CONFIG_SND_I2S_HI6210_I2S`.
- Integration role: builds the standalone HI6210 controller module/object.
- Risks: none beyond config mismatch.
- Study notes: header constants live in `hi6210-i2s.h` but are compiled only via this driver.

## `sources/bpf-next/sound/soc/hisilicon/hi6210-i2s.c`
- Purpose: CPU DAI driver for the Hisilicon HI6210 S2/BT I2S interface, handling clocks, syscon reset/clock gates, DMAengine integration, and extensive register programming during startup and `hw_params`.
- Important symbols: `struct hi6210_i2s` stores syscon/regmap, two clocks, DMA data, cached format/rate/bits/channels, and master/slave state; `hi6210_i2s_startup()` enables clocks and prepares the codec/I2S path; `hi6210_i2s_set_fmt()` validates `BC_FC` or `BP_FP` and I2S/left/right-justified modes; `hi6210_i2s_hw_params()` configures sample format/rate/channel layout, DMA width/burst, and numerous mixer/filter/I2S registers; `hi6210_i2s_trigger()` toggles TX/RX bits.
- Dependencies: uses `syscon_regmap_lookup_by_phandle("hisilicon,sysctrl-syscon")`, named clocks `dacodec` and `i2s-base`, generic DMAengine PCM registration, and register definitions from `hi6210-i2s.h`.
- Integration role: exposes one playback/capture DAI with fixed 2-channel 48 kHz capabilities in the static DAI descriptor, while runtime code programs more rates/formats for the hardware path and DMA endpoint addresses.
- Risks: the code is highly SoC-specific and side-effect heavy. `hw_params()` configures many unrelated mixer/filter bits, so reuse outside the intended S2/BT path may be unsafe. Capability mismatch is notable: static DAI advertises only 48 kHz/16-bit, while `hw_params()` contains broader rate/format handling.
- Study notes: read startup/shutdown and `hw_params()` together. A large part of the driver is board-internal analog/digital path bring-up, not just serial-format configuration.

## `sources/bpf-next/sound/soc/hisilicon/hi6210-i2s.h`
- Purpose: register map and bitfield definition header for the HI6210 I2S block and related mixer/filter units.
- Important symbols: offsets like `HII2S_I2S_CFG`, `HII2S_FS_CFG`, FIFO thresholds, mux/filter config, and data channel registers; enums encode supported word lengths, sample-rate selector values, and format IDs.
- Dependencies: consumed exclusively by `hi6210-i2s.c` in this subset.
- Integration role: isolates hardware ABI constants from control logic, making the driver readable and keeping register writes symbolic.
- Risks: values cover more than the narrow S2 path actually used by the driver; unused definitions can tempt overgeneralization.
- Study notes: the header documents that S2 corresponds to BT and S1 to digital FM on at least some chips, which explains the driver’s path-specific configuration choices.

## `sources/bpf-next/sound/soc/img/Kconfig`
- Purpose: Kconfig menu for Imagination Technologies ASoC components in this subtree.
- Important symbols/configuration: separate tristates for `IMG_I2S_IN`, `IMG_I2S_OUT`, `IMG_PARALLEL_OUT`, `IMG_SPDIF_IN`, `IMG_SPDIF_OUT`, and `IMG_PISTACHIO_INTERNAL_DAC`; most controller drivers select `SND_SOC_GENERIC_DMAENGINE_PCM`.
- Dependencies: menu depends on `MIPS || COMPILE_TEST`; controller entries rely on DMAengine PCM, while the internal DAC is a plain codec-style component.
- Integration role: exposes the full IMG controller/codec family to Kconfig.
- Risks: no fine-grained dependency encoding for clocks/resets/regulators; runtime probe paths must absorb missing resources.
- Study notes: useful map of the subtree: five digital transport blocks plus one internal DAC codec.

## `sources/bpf-next/sound/soc/img/Makefile`
- Purpose: Kbuild mapping for IMG audio drivers.
- Important symbols/configuration: each `CONFIG_SND_SOC_IMG_*` symbol maps to its corresponding object; `CONFIG_SND_SOC_IMG_PISTACHIO_INTERNAL_DAC` builds `pistachio-internal-dac.o`.
- Dependencies: mirrors the Kconfig entries exactly.
- Integration role: assembles the IMG controller and codec modules independently.
- Risks: none beyond standard symbol/object coupling.
- Study notes: confirms the digital transport drivers are separate objects rather than one monolithic platform driver.

## `sources/bpf-next/sound/soc/img/img-i2s-in.c`
- Purpose: DMAengine-backed capture-side CPU DAI driver for IMG I2S input hardware, with per-channel register programming, runtime PM, and saved register state across suspend.
- Important symbols: `struct img_i2s_in` tracks MMIO bases, sys clock, DMA config, active/max channels, and suspend snapshots; `img_i2s_in_hw_params()` derives frame size and packing/filter bits from format and channel count; `img_i2s_in_set_fmt()` programs inversion/left-right delay behavior; `img_i2s_in_dma_prepare_slave_config()` scales `src_maxburst` with active I2S channel pairs.
- Dependencies: needs DT property `img,i2s-channels`, clock `sys`, optional reset `rst`, generic DMAengine PCM registration, and runtime PM helpers.
- Integration role: CPU capture endpoint for multi-lane I2S input blocks. It exposes a single capture DAI whose maximum channel count is derived from DT.
- Risks: register layout depends on `max_i2s_chan_pow_2` to find the per-channel window; wrong DT sizing would corrupt addressing. `set_fmt()` and `hw_params()` temporarily disable active channels and assume clocked register access via runtime PM.
- Study notes: the driver models “channels” as stereo I2S lanes. PCM channel count is divided by two to derive active hardware channels, which is the key mapping to keep in mind.

## `sources/bpf-next/sound/soc/img/img-i2s-out.c`
- Purpose: DMAengine-backed playback-side CPU DAI driver for IMG I2S output hardware with adjustable reference clocking, multiple I2S lanes, and reset-based stop handling.
- Important symbols: `struct img_i2s_out` adds `clk_ref`, `force_clk_active`, reset handle, active-channel tracking, and suspend state; `img_i2s_out_hw_params()` chooses between 256x and 384x reference-clock divisors and enables only the required output lanes; `img_i2s_out_set_fmt()` maps ASoC clock/master/inversion/format fields to core and channel registers; `img_i2s_out_reset()` reapplies a sanitized control state around reset.
- Dependencies: requires `img,i2s-channels`, reset `rst`, clocks `sys` and `ref`, runtime PM, and DMAengine PCM. Supports only `SNDRV_PCM_FORMAT_S32_LE`.
- Integration role: CPU playback endpoint for IMG multichannel I2S output blocks, exposing up to `max_i2s_chan * 2` PCM channels.
- Risks: clock-rate selection is best-effort and another driver may reject `clk_set_rate()`, so the code rereads the effective clock and adapts register bits. Reset behavior preserves some state but drops data path enable, which affects pause/stop semantics.
- Study notes: `force_clk_active` comes from `SND_SOC_DAIFMT_CONT`; this is one of the clearer examples of ASoC clock-mode bits influencing persistent hardware clock gating behavior.

## `sources/bpf-next/sound/soc/img/img-parallel-out.c`
- Purpose: simple playback-only driver for IMG parallel audio output, with minimal format/polarity programming and DMAengine integration.
- Important symbols: `struct img_prl_out`; `img_prl_out_hw_params()` accepts only stereo S24_LE/S32_LE and sets `clk_ref` to `rate * 256`; `img_prl_out_set_fmt()` only interprets clock inversion; `img_prl_out_reset()` uses top-level reset and restores the control register with output disabled.
- Dependencies: requires reset `rst`, clocks `sys` and `ref`, runtime PM for `clk_ref`, and generic DMAengine PCM registration.
- Integration role: narrow CPU playback DAI for a non-I2S parallel transport block.
- Risks: supported ASoC format space is intentionally tiny; no explicit clock-provider/format selection exists beyond edge polarity. The reset routine depends on the reset controller existing and behaving synchronously.
- Study notes: compared with IMG I2S/SPDIF drivers, this is the simplest transport block in the subset and a good starting point for the common probe/runtime-PM pattern.

## `sources/bpf-next/sound/soc/img/img-spdif-in.c`
- Purpose: SPDIF capture CPU DAI driver with configurable clock-recovery parameters, ALSA controls for status/lock tuning, runtime PM, and DMAengine PCM hookup.
- Important symbols: `struct img_spdif_in` stores tracking, lock thresholds, single- vs multi-frequency acquisition settings, active flag, and cached write-only ACLKGEN registers; `img_spdif_in_do_clkgen_single/multi()` compute nominal/hold increments from `clk_sys`; mixer controls expose IEC958 status, multi-frequency tables, TRK, and lock thresholds; `img_spdif_in_trigger()` starts/stops lock acquisition by setting `SRT`/`SRD`.
- Dependencies: needs clock `sys`, optional reset `rst`, runtime PM, DMAengine PCM, and the ALSA control layer. Supports only 2-channel `S32_LE`.
- Integration role: CPU capture endpoint for SPDIF input with a richer control plane than the other IMG drivers, allowing userspace to inspect channel status and tune lock behavior.
- Risks: many control writes are rejected while `active` to avoid inconsistent hardware state; multi-frequency mode depends on userspace supplying up to four sane rates. Write-only ACLKGEN registers must be shadowed in RAM for suspend/resume.
- Study notes: this file is a good example of an ASoC CPU DAI exposing non-audio ALSA controls tightly coupled to hardware acquisition logic, not just PCM streaming knobs.

## `sources/bpf-next/sound/soc/img/img-spdif-out.c`
- Purpose: SPDIF playback CPU DAI driver with IEC958 status controls, reference-clock selection, reset handling, and DMAengine-backed transport.
- Important symbols: `struct img_spdif_out` stores clock/reset resources plus suspend snapshots; `img_spdif_out_controls` expose IEC958 playback mask/default state; `img_spdif_out_set_status()` writes CSL/CSH registers under spinlock; `img_spdif_out_hw_params()` picks 256x vs 384x reference-clock ratios and updates `IMG_SPDIF_OUT_CTL_CLK_MASK`; `img_spdif_out_reset()` preserves control/status across reset.
- Dependencies: requires reset `rst`, clocks `sys` and `ref`, runtime PM, and DMAengine PCM. Playback format is fixed to stereo `S32_LE`.
- Integration role: CPU playback endpoint for IMG SPDIF output, with user-visible channel-status programming suitable for consumer/professional SPDIF use.
- Risks: clock-rate negotiation is approximate and influenced by external clock consumers. Status writes are protected by a spinlock, but callers still need to respect reset/trigger timing.
- Study notes: the ALSA IEC958 control plumbing mirrors the input driver’s status inspection path, but here the values are writable and survive reset/suspend via cached register copies.

## `sources/bpf-next/sound/soc/img/pistachio-internal-dac.c`
- Purpose: codec-style driver for the Pistachio SoC internal DAC, handling regulator-powered bring-up, syscon-backed register access, runtime PM, DAPM widgets/routes, and a simple playback switch.
- Important symbols: `struct pistachio_internal_dac` contains `regmap` and `VDD` regulator; `pistachio_internal_dac_reg_writel()` writes indirect GTI address/data/WE sequences; `pistachio_internal_dac_pwr_on/off()` sequence reset, power bit, and powerdown control; component driver exposes one playback DAI and DAPM endpoints `AOUTL`/`AOUTR`.
- Dependencies: needs syscon phandle `img,cr-top`, regulator `VDD`, runtime PM, and ASoC codec/component registration. Supported formats are `S24_LE` and `S32_LE`.
- Integration role: on-SoC sink codec component intended to pair with an SoC CPU DAI/machine driver rather than provide DMA/transport itself.
- Risks: probe requires specific regulator voltages of 1.8 V or 3.3 V and fails otherwise. Power sequencing is manual and hardware-specific; mistakes in GTI indirect writes would be hard to debug.
- Study notes: unlike the other IMG files, this is a codec component with DAPM and mixer controls, not a CPU DAI transport block. Its indirect register write helper is the most hardware-specific part.

## `sources/bpf-next/sound/soc/intel/Kconfig`
- Purpose: top-level Kconfig for Intel ASoC support in this subtree, spanning SST-era DSP platforms, ACPI matching helpers, Keembay, AVS, and board/codec submenus.
- Important symbols/configuration: `SND_SOC_INTEL_SST_TOPLEVEL` gates older SST drivers; `SND_SOC_INTEL_CATPT`, `SND_SST_ATOM_HIFI2_PLATFORM_{PCI,ACPI}`, `SND_SOC_ACPI_INTEL_MATCH`, `SND_SOC_INTEL_KEEMBAY`, and `SND_SOC_INTEL_AVS` define major platform families; it also sources `sound/soc/intel/avs/boards/Kconfig` and `sound/soc/intel/boards/Kconfig`.
- Dependencies: many entries depend on `X86`, `PCI`, `ACPI`, `COMMON_CLK`, or debug features, and select a broad set of Intel DSP/HDA/ACPI helper subsystems.
- Integration role: orchestration layer for the Intel audio stack rather than a driver implementation; it determines which large subdirectories participate in the build.
- Risks: config relationships are nontrivial, especially mutual exclusion and platform overlap between legacy SST and SOF flows. The help text documents some of this, but actual behavior spans sourced submenus not shown here.
- Study notes: in this subset, the visible source implementation tie-in is mainly the Atom Makefile; the Kconfig mostly maps the larger Intel architecture layout.

## `sources/bpf-next/sound/soc/intel/Makefile`
- Purpose: Kbuild entry point for Intel ASoC subdirectories.
- Important symbols/configuration: always includes `common/` and `boards/` when `CONFIG_SND_SOC` is enabled; conditionally adds `atom/`, `catpt/`, `keembay/`, and `avs/`.
- Dependencies: keyed off the major Intel config symbols from the sibling `Kconfig`.
- Integration role: fans configuration choices into subdirectory builds rather than individual objects.
- Risks: none in itself; actual complexity is in the downstream subtrees.
- Study notes: helpful for scoping. In this prompt subset, only `atom/Makefile` is expanded further.

## `sources/bpf-next/sound/soc/intel/atom/Makefile`
- Purpose: Kbuild definition for the Intel Atom HiFi2 platform aggregation object and its DSP subdirectory.
- Important symbols/configuration: builds `snd-soc-sst-atom-hifi2-platform.o` from `sst-mfld-platform-pcm.o`, `sst-mfld-platform-compress.o`, and `sst-atom-controls.o`; also descends into `sst/` under the same config.
- Dependencies: tied to `CONFIG_SND_SST_ATOM_HIFI2_PLATFORM`.
- Integration role: bundles the Atom platform PCM/compress/control pieces into one module and ensures the supporting DSP code is compiled.
- Risks: the visible file only shows build composition, not ABI boundaries between the aggregate object and `sst/`.
- Study notes: this Makefile indicates the Atom platform support is split between generic-facing PCM/control code and a deeper DSP-specific subtree.
