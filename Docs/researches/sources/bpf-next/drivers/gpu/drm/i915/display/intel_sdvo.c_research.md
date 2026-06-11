# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_sdvo.c

Source group: `group-001667-7de8329cb638`
Grouped report: `Docs/researches/groups/group-001667-7de8329cb638_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_sdvo.c`
- Purpose: full i915 SDVO encoder driver for legacy Intel display hardware. It handles SDVO register programming, the SDVO I2C command protocol, connector creation/detection, mode validation, TV/LVDS quirks, HDMI audio/infoframes, and DDC proxying.
- Important symbols/configuration:
  - Core state structs: `intel_sdvo`, `intel_sdvo_connector`, `intel_sdvo_connector_state`, `intel_sdvo_ddc`.
  - Output classification macros: `IS_TV`, `IS_TMDS`, `IS_LVDS`, `IS_DIGITAL`, `HAS_DDC`, plus output masks.
  - Command path: `intel_sdvo_write_cmd()`, `intel_sdvo_read_response()`, `intel_sdvo_get_value()/set_value()`, `intel_sdvo_read_byte()`.
  - Timing conversion: `intel_sdvo_get_dtd_from_mode()`, `intel_sdvo_get_mode_from_dtd()`, preferred-input helpers.
  - Modeset hooks: `intel_sdvo_compute_config()`, `intel_sdvo_pre_enable()`, `intel_enable_sdvo()`, `intel_disable_sdvo()`, `intel_sdvo_get_config()`.
  - Discovery/init: `intel_sdvo_get_capabilities()`, `intel_sdvo_output_setup()`, `intel_sdvo_*_init()` for DVI/TV/VGA/LVDS, `intel_sdvo_init()`.
- Dependencies: Linux I2C core; DRM EDID/ELD/infoframe helpers; many i915 subsystems (`intel_panel`, `intel_audio`, `intel_hdmi`, `intel_hotplug`, `intel_de`, `intel_link_bw`, connector/encoder atomic helpers).
- Integration role: this is the bridge between generic DRM atomic state and the SDVO device’s private command ABI. It translates connector state into SDVO commands, sets port registers, exposes properties, and reconstructs hardware state during readout/verification.
- Risks:
  - Very sequencing-sensitive hardware protocol: comments explicitly require some writes to be “immediately preceding” I2C transfers, double-register writes, and polling retries with mixed `udelay/msleep`.
  - Many platform quirks and magic workarounds (`HAS_PCH_SPLIT`, IBX/CPT/945/G33/Pineview branches), so regression risk is high when refactoring.
  - Several paths intentionally ignore failures or use best-effort behavior, eg preferred-input fetches cast to `(void)`, output/input timing programming logs but continues, hotplug re-enable is one-shot.
  - Packed command layouts and bit copies (`memcpy` between integers and protocol structs) are ABI-sensitive.
  - Device-global state like target input/output and control-bus switch means concurrent/incorrect command ordering could break reads.
- Study notes:
  - Read this in layers: low-level I2C protocol, DTD/mode translation, connector/property handling, then atomic enable/disable flow.
  - TV handling is materially different: custom mode tables, enhancement properties, fixed PLL values, and slower response expectations.
  - HDMI-on-SDVO is bolted onto the legacy path via encode/colorimetry/audio/infoframe commands rather than native HDMI register blocks.
