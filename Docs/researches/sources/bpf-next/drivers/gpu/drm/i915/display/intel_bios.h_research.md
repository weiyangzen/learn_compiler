# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_bios.h

Source group: `group-001647-b91224bedd7e`
Grouped report: `Docs/researches/groups/group-001647-b91224bedd7e_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_bios.h`
- Purpose: public interface for VBT-derived display/panel capability queries and lifecycle.
- Important symbols/configuration: `enum intel_backlight_type`; init/fini functions for global VBT and per-panel state; presence/capability queries (`intel_bios_is_*`, `intel_bios_encoder_supports_*`); signal/config helpers for link rate, lane count, AUX/DDC mapping, TMDS clock, level shift, lane reversal, HPD invert, and DSC parameter extraction.
- Dependencies: forward declarations for display/panel/encoder/EDID state; implementation is in `intel_bios.c`.
- Integration role: isolates the rest of i915 display code from raw VBT structures; callers consume parsed policy instead of touching firmware data directly.
- Risks: many helpers are version-gated in the implementation and may return neutral defaults (`0`, `false`, `PORT_NONE`) when data is absent; callers must distinguish “unsupported” from “not described.”
- Study notes: this header is the clean contract; the comment explicitly says private VBT structs should stay hidden in `intel_vbt_defs.h`.
