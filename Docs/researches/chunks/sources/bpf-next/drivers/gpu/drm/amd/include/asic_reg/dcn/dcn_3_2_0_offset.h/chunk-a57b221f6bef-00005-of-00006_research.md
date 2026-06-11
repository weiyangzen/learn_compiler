## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h`

This chunk is a generated-style AMD DCN 3.2 register offset header. It contains only C preprocessor constants: register symbolic names mapped to MMIO register offsets plus matching `_BASE_IDX` constants. No functions, structs, executable logic, include guards, or bitfield masks are visible in this partial view.

Important symbol groups visible here:

- DIG/AFMT/VPG/DME blocks for display encoders `DIG4`, `AFMT0..5`, `VPG0..8`, and `DME0..9`. These cover HDMI audio formatting, generic packet generation, display metadata, and memory/control registers.
- DP AUX blocks `DP_AUX0..4`, with AUX control/status/data, DPHY TX/RX control/status, GTC sync, and PHY wake control registers.
- DIO/DCIO global blocks: I2C/DDC control and transaction registers, scratch registers, DIO clock/power/link control, DCIO clock/ref clock, UNIPHY channel crossbar, pattern generator, soft reset, GPIO/DDC/HPD/AUX pad controls.
- UNIPHY macro reserved ranges for `UNIPHY0..4`, each exposing sequential `UNIPHY_MACRO_CNTL_RESERVED0..57` registers.
- Panel power sequencing and backlight PWM registers under `PWRSEQ`.
- DSC blocks `DSC0..3`, including top control/debug, DSCCIF config, DSCC config/status, PPS config registers `0..22`, error counters, rate buffer fullness, memory power, and debug bus/data.
- HPO blocks for high-performance output: HPO top, DP stream mapper, HPO HDMI stream encoder `AFMT5`/`VPG5`/`DME5`, DP stream encoders `0..3`, APG audio packet generators, DME, VPG, and `DP_SYM32_ENC0..2` 128b/132b-style stream encoder registers. The chunk ends mid-block at `dcn_dc_hpo_dp_stream_enc3_vpg_vpg_disp`.

Dependencies and integration role: downstream AMDGPU DC code likely includes this header together with matching shift/mask headers to build register tables for DCN 3.2 ASIC support. The `reg...` names are ABI-adjacent hardware interface constants: C driver code can pass them to MMIO accessor macros, while `_BASE_IDX` selects an address base aperture/index. Most visible legacy DC/DIO registers use base index `2`; HPO top/mapper and HPO HDMI AFMT/VPG/DME use base index `3`; HPO DP stream-related blocks in this chunk mostly use `2`.

Risks: correctness depends entirely on exact numeric values. A single wrong offset or `_BASE_IDX` can direct MMIO reads/writes to the wrong hardware register, causing display bring-up failures, audio/packet corruption, AUX/I2C failures, panel power sequencing issues, or GPU hangs. Repeated generated patterns also make review error-prone: similar names differ only by instance number and offset stride. The file is partial here, so do not assume surrounding guards, generation comments, or additional instances beyond what is visible.

Study notes: read this as a register map, not hand-authored control flow. Track each block by the `addressBlock` comment and instance suffix. Notice recurring per-instance strides: AFMT/VPG/DME for `0..4` are clustered around `0x20xx..0x24xx`, DP AUX instances advance through `0x1f50..0x1fd6`, DSC instances advance from `0x3000` upward, and HPO DP stream encoder groups advance around `0x3623`, `0x36f7`, `0x37cb`, and `0x389f`. For behavioral meaning, pair these offset definitions with the corresponding mask/shift header and the AMD DCN code that initializes encoder, AUX, GPIO, DSC, and HPO register tables.
