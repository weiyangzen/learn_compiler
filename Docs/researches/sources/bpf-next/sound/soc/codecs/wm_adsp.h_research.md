# Research: sources/bpf-next/sound/soc/codecs/wm_adsp.h

Source group: `group-004350-0256d4f36cc2`
Grouped report: `Docs/researches/groups/group-004350-0256d4f36cc2_research.md`

## `sources/bpf-next/sound/soc/codecs/wm_adsp.h`
- Purpose: Public interface for the shared ADSP support layer.
- Important symbols/configuration: `struct wm_adsp` embeds `struct cs_dsp` plus firmware naming fields, boot/control callbacks, preload/fatal state, and compressed-buffer lists. Macros `WM_ADSP1`, `WM_ADSP2_PRELOAD_SWITCH`, `WM_ADSP2`, and `WM_ADSP_FW_CONTROL` generate DAPM widgets and ALSA controls for codec drivers. Prototypes cover init, lifecycle, firmware selection, compressed-stream ops, control access, and KUnit-only helpers.
- Dependencies: Pulls in `cs_dsp`, `wmfw`, ASoC DAPM, and compressed-audio headers.
- Integration role: Shared contract used by codec drivers to embed one or more DSP instances and wire them into their component/DAPM definitions.
- Risks: `struct wm_adsp` is stateful and cross-cuts power, firmware, control, and buffer logic; misuse of flags like `wmfw_optional`, `bin_mandatory`, or `toggle_preload` changes runtime semantics materially.
- Study notes: The widget macros are central for understanding how codec-local DAPM graphs connect to the generic implementation in `wm_adsp.c`.
