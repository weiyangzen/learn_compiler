## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.2 register field header. It defines C preprocessor macros for bit shifts and masks used to access hardware registers in AMD display blocks. The visible portion covers Display Stream Compression Controller instances, HPO top-level routing/clocking, HDMI/DP audio and metadata packet generators, DP stream encoders, and part of a DP 32-symbol encoder.

Important symbol families:

- `DSCC0_*`, `DSCC1_*`, `DSCC2_*`, `DSCC3_*`: DSC compressor/control register fields.
  - PPS programming fields include DSC version, bits-per-pixel/component, picture/slice dimensions, rate-control thresholds, QP ranges, BPG offsets, model sizes, and chunk size.
  - Runtime/status fields include double-buffer update pending, rate buffer overflow/underflow interrupts, squared-error counters, max absolute error counters, and rate buffer fullness.
  - Memory power fields expose force/disable/state controls for DSCC and native 4:2:2 memory.
- `DSCCIF0_*` through `DSCCIF3_*`: DSC input interface fields for underflow recovery/status/interrupts, input pixel format, bits per component, double-buffer pending, and picture dimensions.
- `DSC_TOP0_*` through `DSC_TOP3_*`: DSC top-level clock/debug fields such as `DSC_CLOCK_EN`, display clock gating disable, DSCC clock gating disable, and debug clock mux selection.
- `HPO_TOP_*`: High Performance Output top-level clock and IO controls. `HPO_TOP_CLOCK_CONTROL` contains many clock gate-disable fields for display, SOC, HDMI stream/char clocks, DP stream clock, and symbol clocks.
- `DP_STREAM_MAPPER_CONTROL0` through `3`: maps a DP stream to a link target using a 3-bit field.
- `AFMT5_*`: HDMI audio formatter fields for audio packets, infoframes, IEC 60958 channel-status words, audio CRC, ramp/test generation, status, source select, and memory power.
- `DME5_*`, `DME6_*`: metadata engine controls, including requestor ID, enable, stream type, double-buffer pending/taken/clear, disable, missed transmission status/clear, and memory power.
- `VPG5_*`, `VPG6_*`: video packet generator fields for generic packet indexed data, frame/immediate update controls for generic packets 0-14, status/conflict handling, memory power, ISRC data, and MPEG infoframe fields.
- `DP_STREAM_ENC0_*`: DP stream encoder controls for clock enable/status, pixel/audio stream mux source selection, clock-ramp FIFO controls/status, and spare register.
- `APG0_*`: DP audio packet generator controls, reset/status, enable, stream ID, debug audio generation, packet source selection, CRC, FIFO overflow status, output active status, memory power, and spare.
- `DP_SYM32_ENC0_*`: DP symbol encoder fields for enable/reset, video FIFO reset/overflow, MSA double buffering, pixel format, MSA payload registers, HBlank symbol width, and SDP/GSP packet controls. The chunk ends mid-definition in `DP_SYM32_ENC0_DP_SYM32_ENC_SDP_GSP_CONTROL14`.

Dependencies are implicit: these macros are meant to be consumed by AMDGPU/DCN driver code that performs register read-modify-write operations using matching register address definitions elsewhere. This file supplies only field layout constants, not register addresses, helper functions, types, or behavior.

Integration role: this header is ABI/hardware-interface-relevant source. Driver code uses these exact masks and shifts to pack/unpack register fields for DCN 3.2 hardware. The repeated instance prefixes encode hardware block replication rather than software abstraction.

Risks and caveats:

- The chunk starts in the middle of a previous macro and ends in the middle of `DP_SYM32_ENC0...CONTROL14`, so this is not a complete file view.
- Duplicate visible definitions exist for `DSC_TOP0_DSC_DEBUG_CONTROL__DSC_DBG_EN__SHIFT` and related masks. They appear identical in value, so functionally benign in C preprocessing, but duplicate generated macros can trigger redefinition diagnostics depending on compiler flags.
- Typo-like field names such as `CONFLICT_OCCURED` are part of the hardware naming surface and should not be “fixed” locally without matching generated sources and users.
- These constants are fragile: changing a shift or mask silently changes hardware programming behavior.
- Many masks use `L` suffix and full-width values like `0xFFFFFFFFL`; users should ensure consuming code treats them as the expected unsigned register width.

Study notes:

- The naming convention is `BLOCK_REGISTER__FIELD__SHIFT` and `BLOCK_REGISTER__FIELD_MASK`.
- Most fields are packed into 32-bit registers; masks directly show field width and position.
- DSCC PPS config registers mirror Display Stream Compression picture parameter set layout.
- HPO, VPG, DME, APG, DP stream encoder, and DP symbol encoder macros together describe the HDMI/DP output path around packet/audio/metadata generation and stream encoding.
- This file should be treated as generated hardware description data, not hand-authored logic.
