## `sources/bpf-next/sound/hda/codecs/generic.c`
- Purpose: core “generic HD-audio codec parser” for analog/digital HDA codecs. It turns BIOS pin config plus codec graph topology into `nid_path` routes, mixer controls, jack-detect behavior, power-management policy, and PCM descriptors.
- Important symbols:
  `snd_hda_gen_spec_init()`, `snd_hda_gen_parse_auto_config()`, `snd_hda_gen_build_controls()`, `snd_hda_gen_build_pcms()`, `snd_hda_gen_init()`, `snd_hda_gen_remove()`, `snd_hda_gen_stream_pm()`, `snd_hda_gen_shutup_speakers()`.
  Internal heavy lifters are path discovery/manipulation (`snd_hda_add_new_path()`, `snd_hda_activate_path()`, `fill_and_eval_dacs()`, `parse_output_paths()`), control synthesis (`add_control*()`, `create_*_ctls()`), and policy hooks for automute/automic/power.
- Configuration/state model: `parse_user_hints()` maps firmware/user hints into `hda_codec` and `hda_gen_spec` flags such as `auto_mute_via_amp`, `indep_hp`, `power_down_unused`, `add_jack_modes`, `multi_cap_vol`, `inv_dmic_split`, and `mixer_nid`. The rest of the file branches heavily on those flags.
- Dependencies: uses ALSA HDA core graph queries (`snd_hda_get_conn_list`, `get_wcaps`, `query_amp_caps`), jack framework (`snd_hda_jack_detect_enable_callback`), beep support, LED classdev support, vmaster helpers, and PCM helpers such as `snd_hda_multi_out_*`.
- Integration role: this is effectively the common implementation behind “auto-parser” codec drivers. `snd_hda_gen_probe()` allocates `hda_gen_spec`, parses pin defcfg, and installs `generic_codec_ops`; many exported helpers are meant to be reused by vendor-specific codec drivers.
- Risks:
  path indices are 1-based and invalidated by zeroing structs, so stale `path_idx` consumers are easy to get wrong;
  route selection mixes graph search, heuristic “badness” scoring, and shared-DAC fallback, so behavior depends on subtle ordering;
  automute/power-save code mutates cached pinctl/amp state from multiple paths and callbacks, making regressions likely around shared widgets;
  capture handling has several mutually exclusive modes (`dyn_adc_switch`, `auto_mic`, `multi_cap_vol`, HP/mic sharing) that are hard to reason about locally.
- Study notes: read in this order: `hda_gen_spec_init()`/`generic.h` data structures, path parsing (`__parse_nid_path` onward), output assignment (`fill_and_eval_dacs()` / `parse_output_paths()`), control creation, input/capture parsing, then runtime flows (`snd_hda_gen_init()`, jack callbacks, PCM ops). The file is a state machine more than an algorithmic module.

## `sources/bpf-next/sound/hda/codecs/generic.h`
- Purpose: public/internal contract for the generic HDA auto-parser. It defines route structures, parser state, flags, hooks, and exported helper prototypes used by `generic.c` and vendor codecs.
- Important symbols:
  `struct nid_path` is the central route representation with `path[]`, `idx[]`, `multi[]`, `ctls[]`, and runtime flags (`active`, `pin_enabled`, `pin_fixed`, `stream_enabled`).
  `struct hda_gen_spec` is the large per-codec state object holding DAC/ADC tables, parsed paths, controls, automute/automic state, multi-io config, hooks, and LED integration.
- Configuration details: many single-bit fields in `hda_gen_spec` are parser policy switches, split into “set before parse” behavior flags (`suppress_auto_mute`, `no_multi_io`, `indep_hp`, `add_jack_modes`, `power_down_unused`) and runtime state (`auto_mic`, `dyn_adc_switch`, `indep_hp_enabled`, `have_aamix_ctl`).
- Dependencies: includes `linux/leds.h` and `hda_auto_parser.h`; relies on ALSA HDA core types such as `hda_nid_t`, `struct hda_multi_out`, `struct hda_pcm_stream`, `struct hda_input_mux`, `struct snd_array`, `struct hda_vmaster_mute_hook`.
- Integration role: this header exposes the reusable generic parser API (`snd_hda_gen_parse_auto_config`, `snd_hda_gen_build_controls`, `snd_hda_gen_build_pcms`, automute helpers, power helpers, LED helpers) for other codec implementations.
- Risks:
  `struct hda_gen_spec` is very dense and mixes parse-time config, runtime state, callbacks, and UI objects, so invariant boundaries are weak;
  fixed-size arrays (`all_dacs[16]`, `multi_io[4]`, path index grids) mean behavior depends on HDA topology fitting historical assumptions;
  many flags are interdependent but undocumented beyond short comments.
- Study notes: pair this header with `generic.c`; most comments here are the best map to what the C code is trying to maintain.

## `sources/bpf-next/sound/hda/codecs/hdmi/Kconfig`
- Purpose: Kconfig entrypoint for HDMI/DisplayPort HDA codec drivers.
- Important configuration:
  `SND_HDA_CODEC_HDMI` is the umbrella tristate.
  Subdrivers are split into `GENERIC`, `SIMPLE`, `INTEL`, `ATI`, `NVIDIA`, `NVIDIA_MCP`, and `TEGRA`.
  `SND_HDA_INTEL_HDMI_SILENT_STREAM` enables always-on silent stream/KAE for Intel HDMI.
- Dependencies/selection:
  `SND_HDA_CODEC_HDMI_GENERIC` selects `SND_DYNAMIC_MINORS` and `SND_PCM_ELD`, with the explicit note that dynamic minors are mandatory for DP MST multi-stream handling.
  Vendor configs default to `y` and mostly select either the generic or simple HDMI support layer.
- Integration role: determines which codec driver objects from `hdmi/Makefile` get built and documents the feature split between shared generic/simple layers and vendor glue drivers.
- Risks:
  defaults are broad, so most builds include many HDMI codec drivers unless `EXPERT` is used;
  enabling Intel silent stream trades latency behavior against power/resource retention.
- Study notes: useful for understanding intended layering: Intel/ATI/Nvidia/Tegra are thin vendor adapters on top of `hdmi.c` or `simplehdmi.c`.

## `sources/bpf-next/sound/hda/codecs/hdmi/Makefile`
- Purpose: maps Kconfig symbols to codec-specific module objects under `sound/hda/codecs/hdmi`.
- Important symbols/config:
  shared include path via `subdir-ccflags-y += -I$(src)/../../common`;
  module compositions such as `snd-hda-codec-hdmi-y := hdmi.o eld.o` and one-object vendor drivers like `atihdmi.o`, `intelhdmi.o`, `nvhdmi.o`.
- Dependencies: the generic HDMI module explicitly bundles `eld.o`, showing ELD parsing is a reusable support unit rather than vendor-local logic.
- Integration role: build-layer evidence for the architecture implied by Kconfig: generic/shared HDMI support plus vendor-specific probe/init shims.
- Risks: object naming is close but not identical to config symbols, so tracing final module contents requires checking both Kconfig and Makefile; the common include path means local headers from `sound/hda/common` are part of this subsystem’s ABI surface.
- Study notes: start here when mapping source files to modules and understanding whether a symbol lands in a shared HDMI module or a vendor module.

## `sources/bpf-next/sound/hda/codecs/hdmi/atihdmi.c`
- Purpose: AMD/ATI HDMI/DP codec driver that layers vendor-specific verbs, ELD emulation, channel-map handling, and stream setup on top of the generic HDMI codec framework.
- Important symbols:
  `get_eld_ati()` fabricates an ELD block from AMD-specific verbs because the hardware does not expose standard ELD.
  `atihdmi_pin_set_slot_channel()` / `atihdmi_pin_get_slot_channel()` implement slot remapping.
  `atihdmi_setup_stream()` adds AMD ramp-rate programming before calling `snd_hda_hdmi_setup_stream()`.
  `atihdmi_probe()` wires vendor ops into `struct hdmi_spec`, adjusts converter caps, and initializes DRM audio-component integration.
- Configuration/hardware split: `is_amdhdmi_rev3_or_later()` and `has_amd_full_remap_support()` gate behavior. Pre-rev3 hardware only supports paired channel remap; rev3+ enables full per-channel remap and sink metadata retrieval.
- Dependencies: relies on shared HDMI infrastructure from `hdmi_local.h`/generic HDMI helpers, HDA codec verb I/O, channel-map helpers (`snd_hdac_*`), unaligned little-endian stores, and DRM audio component callbacks.
- Integration role: vendor-specific `hda_codec_ops` delegates most lifecycle hooks to generic HDMI implementations while overriding pin ELD/infoframe/HBR/stream/chmap behavior. It also exposes fixed pin-to-port mappings for GPU audio component binding.
- Risks:
  ELD is synthetic and depends on a sequence of proprietary verbs, so partial/invalid sink info can silently degrade capability reporting;
  paired remap mode on older hardware imposes unusual validation constraints and silent companion-slot behavior;
  hardcoded pin/port mapping (`pin_nid / 2 - 1`) assumes AMD widget numbering conventions.
- Study notes: compare `atihdmi_probe()` against the generic HDMI probe path to see exactly what AMD overrides; `get_eld_ati()` is the key function for capability reporting, and the paired-remap helpers explain legacy channel-map quirks.

## `sources/bpf-next/sound/hda/codecs/hdmi/eld.c`
- Purpose: shared ELD (EDID-Like Data) fetch, decode-support, procfs inspection, and PCM-capability derivation for HDMI codecs.
- Important symbols:
  `snd_hdmi_get_eld_size()` and `snd_hdmi_get_eld()` read the hardware ELD buffer through standard HDMI verbs.
  `snd_hdmi_print_eld_info()` / `snd_hdmi_write_eld_info()` provide procfs debug/edit hooks when `CONFIG_SND_PROC_FS` is enabled.
  `snd_hdmi_eld_update_pcm_info()` reduces PCM stream capabilities to what the monitor advertises in parsed ELD SADs.
- Dependencies: ALSA HDA core verb access, parsed HDMI ELD structures (`struct snd_parsed_hdmi_eld`, `struct snd_cea_sad`), and HDA channel-map support headers.
- Integration role: reusable utility layer for HDMI codec drivers. Generic/vendor drivers fetch ELD here, then use the parsed sink capabilities to constrain exposed playback formats/rates/channel counts.
- Risks:
  `snd_hdmi_get_eld()` explicitly races with graphics-driver ELD updates and returns `-EINVAL` on transient invalid bytes;
  it contains hardware-specific workarounds like forcing size `128` if zero;
  procfs write support can mutate parsed ELD state for debugging, so behavior may diverge from hardware truth in debug scenarios.
- Study notes: the critical runtime path is `snd_hdmi_get_eld()` plus `snd_hdmi_eld_update_pcm_info()`: first fetch/validate sink data, then intersect sink-advertised capabilities with codec-advertised capabilities.
