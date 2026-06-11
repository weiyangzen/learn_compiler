# Research: sources/bpf-next/sound/soc/codecs/wcd-mbhc-v2.h

Source group: `group-004327-427e5031a723`
Grouped report: `Docs/researches/groups/group-004327-427e5031a723_research.md`

## `sources/bpf-next/sound/soc/codecs/wcd-mbhc-v2.h`
Purpose: public MBHC interface and hardware-abstraction definitions for codec drivers.

Important symbols/configuration:
- `enum wcd_mbhc_field_function` enumerates logical MBHC register fields; codec drivers map these to concrete registers/masks with `WCD_MBHC_FIELD(...)`.
- `struct wcd_mbhc_config` holds board/policy data: button thresholds, headset/headphone thresholds, line-in threshold, Type-C mux mode, moisture options, jack switch polarity, micbias settings, and optional GND/MIC swap callback.
- `struct wcd_mbhc_intr` names all required IRQ lines.
- `struct wcd_mbhc_cb` is the codec-facing vtable for clocks, micbias, pull-up/down, impedance, moisture, threshold programming, etc.
- Enums cover plug type, events, detection mode, micbias control flags, headphone type, and pull-up current selections.
- Public API is conditionally compiled; when `CONFIG_SND_SOC_WCD_MBHC` is off, inline stubs return `-ENOTSUPP`/safe defaults.

Dependencies/integration:
- This header is the integration contract between generic MBHC logic and codec-specific register layouts plus board DT policy.

Risks:
- The callback surface is large and loosely typed; partial implementations can compile but fail functionally if required behavior is omitted.
- Some enum names overlap with codec-local enums (`MIC_BIAS_*`, `MICB_*`), so include ordering and namespace awareness matter.

Study notes:
- Read this header first when connecting a new codec to MBHC.
- The `fields[] + callbacks + config + IRQ ids` quartet defines the whole porting surface.
