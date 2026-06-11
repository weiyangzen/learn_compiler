## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.6.0 register bitfield mask/shift header. It defines preprocessor constants for Azalia HDMI/DP audio codec endpoint register fields, mainly for `AZF0ENDPOINT2` through a partial `AZF0ENDPOINT6` block. The file does not contain executable logic; its purpose is to provide symbolic bit positions and masks for MMIO/register access code elsewhere in the AMD DRM display/audio stack.

Important symbols are consistently named as:

- `...__FIELD__SHIFT`: bit offset for a register field.
- `...__FIELD_MASK`: bit mask for the same field.
- Address block comments such as `// addressBlock: azf0endpoint3_endpointind` group repeated endpoint register definitions.

Visible register groups include converter capabilities and controls, pin capabilities and controls, audio descriptors, multichannel controls, sink metadata, interrupt status, LPIB snapshots, IEC 60958 channel-status overrides, lipsync/HBR responses, and hot-plug/audio enable status. Examples include `CODEC_CONVERTER_CONTROL_CONVERTER_FORMAT`, `CODEC_CONVERTER_CONTROL_DIGITAL_CONVERTER`, `CODEC_PIN_CONTROL_CHANNEL_SPEAKER`, `CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR0..13`, `CODEC_PIN_CONTROL_MULTICHANNEL_ENABLE`, and `CODEC_PIN_CONTROL_HOT_PLUG_CONTROL`.

Dependencies are implicit C preprocessor use only. Consumers are expected to include this header alongside address-definition headers and register access macros that combine masks/shifts with reads and writes. The constants encode ABI-relevant hardware layout: changing values would alter how driver code programs audio endpoint registers.

Integration role: this header is part of the AMDGPU display register definition layer for DCN 3.6.0 ASICs. It lets higher-level driver code manipulate individual fields without hard-coded literals, especially for HDMI/DP audio codec endpoint state, audio format negotiation, sink descriptors, and interrupt/status handling.

Risks and caveats:

- The chunk starts mid-definition and ends mid-line, so file guards, includes, earlier endpoints, and later endpoint fields are not visible.
- Definitions are highly repetitive across endpoints; copy-generation errors would be hard to spot manually.
- Masks use `L` suffix constants; consumers should use compatible integer widths when composing values.
- Field names such as `AUDIO_ENABLED_MASK_MASK` are mechanically generated and awkward but appear intentional because the field itself is named `AUDIO_ENABLED_MASK`.
- Any mismatch between these constants and hardware documentation can cause silent register programming bugs.

Study notes: treat this as hardware schema, not hand-written algorithmic code. The useful reading pattern is to group by endpoint, then by register, then verify that each mask matches its shift and field width. Repeated endpoint blocks suggest the hardware exposes multiple similar Azalia audio endpoints with mostly identical register layouts.
