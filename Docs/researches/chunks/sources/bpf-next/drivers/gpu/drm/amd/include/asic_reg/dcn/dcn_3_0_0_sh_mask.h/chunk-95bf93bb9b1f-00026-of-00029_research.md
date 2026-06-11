## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`

This chunk is a generated bitfield header for AMD DCN 3.0.0 register programming. It contains only `#define` constants of the form `__SHIFT` and `__MASK`, used to pack/unpack MMIO register fields; there is no executable logic, validation, or tests in view.

Visible register families:
- `ABM2/3/4/5_*`: adaptive backlight management and backlight PWM blocks. The chunk shows replicated per-instance control for ambient/user/target/current brightness, duty cycle, ACE thresholds/slopes, histogram/luma stats, sample-rate counters, read-progress flags, and register/master lock bits such as `ABM*_DC_ABM1_HG_MISC_CTRL`, `ABM*_DC_ABM1_ACE_THRES_*`, `ABM*_BL1_PWM_ABM_CNTL`, and `ABM*_DC_ABM1_HGLS_REG_READ_PROGRESS`.
- `CORB_*`, `RIRB_*`, `IMMEDIATE_*`, `DMA_POSITION_*`: Azalia/HDA controller-side ring-buffer, immediate-command, and DMA position registers.
- `AZALIA_F2_CODEC_*`, `AZALIA_F2_CODEC_INPUT_*`, `AUDIO_DESCRIPTOR*`, `SINK_DESCRIPTION*`: Azalia codec function, output pin, input pin, root-node, sink-info, and descriptor registers for HDMI/DP audio capabilities, channel allocation, infoframes, CS overrides, HBR, LPIB snapshots, and sink metadata.
- `SEQ*`, `CRT*`, `GRA*`, `ATTR*`: legacy VGA sequencer, CRT controller, graphics, and attribute-controller bitfields.
- `AZALIA_*CRC*`: channel CRC result registers for audio-path integrity/debug capture.

Dependencies and integration role:
- This header depends only on the preprocessor, but it is clearly meant to be consumed with matching register address definitions and register read/write helpers elsewhere in the AMD DRM display/audio stack.
- The `addressBlock:` comments are important: they partition the macro namespace by hardware IP block and instance, which is how driver code selects the correct register bank.
- The repeated ABM3/4/5 layouts indicate one logical programming model replicated across multiple display pipelines.

Risks:
- Heavy repetition makes wrong-instance use easy: `ABM3_*`, `ABM4_*`, and `ABM5_*` have nearly identical fields.
- Many ABM fields expose lock/update/missed-frame bits; incorrect sequencing around `*_REG_LOCK`, `*_UPDATE_PENDING`, or `*_MISSED_FRAME*` can cause state not to latch at frame boundaries.
- Bit widths vary widely across adjacent fields; any helper that shifts without masking will silently corrupt neighboring fields.
- This partial chunk begins mid-header and does not show the companion address constants, so field semantics are visible but full register mapping is not.

Study notes:
- Read names as `<register>__<field>__SHIFT/MASK`; this file is a field-layout catalog, not policy.
- For ABM, focus on the control flow implied by `*_CNTL`, `*_SAMPLE_RATE`, `*_READ_PROGRESS`, and `*_LOCK` registers before the statistics/result registers.
- For Azalia, separate controller transport (`CORB`/`RIRB`) from codec capability/control (`AZALIA_F2_CODEC_*`) and from sink metadata (`AUDIO_DESCRIPTOR*`, `SINK_DESCRIPTION*`).
- The VGA sections are classic indexed-register definitions preserved for compatibility, not modern DCN-specific display logic.
