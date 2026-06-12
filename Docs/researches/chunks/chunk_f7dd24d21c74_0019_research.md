# Chunk Research: chunk_f7dd24d21c74_0019

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_sh_mask.h`
Line range: 44552-47200

## Scope

This chunk is a generated register-field shift/mask header segment. It contains no functions, structs, executable statements, or inline logic. Its public API surface is the set of C preprocessor constants named as:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Consumers combine these constants with separately defined register address constants and register access helpers elsewhere in the AMDGPU DCN code.

The chunk begins in the middle of the `ABM1_DC_ABM1_HG_MISC_CTRL` definition: lines 44552-44553 contain the remaining masks for `ABM1_DBUF_HGLS_REG_UPDATE_PENDING` and `ABM1_HGLS_REG_LOCK`, while the corresponding register comment and earlier fields are in the previous chunk.

## Register Areas Covered

### ABM / Backlight and Histogram Blocks

The first portion covers the tail of `ABM1` and full repeated blocks for `ABM2` and `ABM3`:

- `ABM1_DC_ABM1_*` tail: luminance statistics, histogram sample controls, histogram bin index/shift flags, `HG_RESULT_1` through `HG_RESULT_24`, and `BL_MASTER_LOCK`.
- `addressBlock: dce_dc_opp_abm2_dispdec`: `ABM2_BL1_PWM_*` backlight/PWM registers and `ABM2_DC_ABM1_*` histogram/luma registers.
- `addressBlock: dce_dc_opp_abm3_dispdec`: same register layout as ABM2 with `ABM3_` prefixes.

Important ABM field groups:

- Backlight/PWM state: ambient light level, user level, target/current ABM level, final/minimum duty cycle.
- PWM ABM control: `BL1_PWM_USE_ABM_EN`, ambient-level enable, automatic current-level update, automatic final-duty-cycle calculation, and update step size.
- PWM update timing and locking: sample-rate counters, reset bits, initial counter value, `BL1_PWM_GRP2_REG_LOCK`, update-pending, frame-start update selection, readback-double-buffer selection, and master-lock bypass.
- ABM core control: `ABM1_EN` and `ABM1_PROCESSING_BYPASS`.
- Input color-space coefficient selection: per-channel `ABM1_IPCSC_COEFF_SEL_B/G/R` plus HGLS lock.
- HGLS read progress: in-progress bits, missed-frame bits, and missed-frame clear bits for HG/LS/BL register reads.
- Histogram/luma scanning: HG bin-count/bit-width/fine-mode selection, scan pixel process override, luma sum/min/max/filtering/pixel-count fields, min/max threshold fields, and min/max pixel count fields.
- Histogram output: packed `HG_RESULT_1` through `HG_RESULT_24` full-width masks and bin shift-index registers.

The ABM2 and ABM3 sections are near-duplicates. A consumer usually treats instance selection by prefix/address table, while the masks and shifts describe the same per-instance bit layout.

### Legacy VGA Indexed Blocks

The chunk defines classic VGA indexed-register bitfields under:

- `addressBlock: vga_vgaseqind`: `SEQ00` through `SEQ04`.
- `addressBlock: vga_vgacrtind`: `CRT00` through `CRT22` subset.
- `addressBlock: vga_vgagrphind`: `GRA00` through `GRA08`.
- `addressBlock: vga_vgaattrind`: `ATTR00` through `ATTR14`.

These macros expose 8-bit legacy VGA sequencer, CRT controller, graphics controller, and attribute controller fields. Covered state includes VGA reset, dot clock/shift modes, map enables, font plane selection, horizontal/vertical timing totals and sync/blank positions, cursor location/shape, display start/pitch, line compare, graphics set/reset and rotate/function select, read/write modes, address selection, palette entries, graphics/text mode selection, blink, pixel panning, map enable, and color select.

### Azalia / HD-Audio Codec and Endpoint Blocks

Most of the chunk covers Azalia/HD-audio register field masks for function group 2 and endpoint 0:

- `addressBlock: azendpoint_f2codecind`
- `addressBlock: azendpoint_descriptorind`
- `addressBlock: azendpoint_sinkinfoind`
- `addressBlock: azf0controller_azinputcrc0resultind`
- `addressBlock: azf0controller_azinputcrc1resultind`
- `addressBlock: azf0controller_azcrc0resultind`
- `addressBlock: azf0controller_azcrc1resultind`
- `addressBlock: azinputendpoint_f2codecind`
- `addressBlock: azroot_f2codecind`
- `addressBlock: azf0stream0_streamind` through `azf0stream15_streamind`
- `addressBlock: azf0endpoint0_endpointind`, ending partway through its audio descriptor definitions.

Key HD-audio field groups:

- Converter format and routing: channel count, bits/sample, sample-base divisor/multiple/rate, stream type, channel ID, and stream ID.
- Digital converter control: `DIGEN`, validity/configuration/pre-emphasis/copyright/non-audio/professional bits, channel status category code, keepalive, stripe control/capability, ramp rate, and GTC presentation timestamp embedding.
- Widget and pin capabilities: audio channel capability, amplifier presence/override, format override where present, stripe, processing widget, unsolicited response, connection list, digital, power control, LR swap, delay, type, jack/pin capabilities, HDMI/DP, VREF, EAPD.
- Pin controls and responses: connection list entries, widget output/input enables, unsolicited response tag/enable, pin sense/presence, configuration default fields, speaker/channel allocation, downmix info, audio descriptors, HBR, lipsync, sink info index/data, remote keepalive, wireless display identification, output status, LPIB snapshot/data/timer, coding type, and format-changed notification fields.
- Audio descriptor indexed block: `AUDIO_DESCRIPTOR0` through `AUDIO_DESCRIPTOR13`, each exposing max channels, supported frequencies, descriptor byte 2, and stereo frequency bits.
- Sink info indexed block: manufacturer/product IDs, sink description length, port IDs, and `SINK_DESCRIPTION0` through `SINK_DESCRIPTION17`.
- CRC result blocks: input CRC0/CRC1 and CRC0/CRC1 channel result registers for channels 0-7.
- Input endpoint F2 codec: input-side converter format/routing/digital converter, input widget/pin controls, multichannel enables, HBR, LPIB snapshot/data/timer, input status control, infoframe, channel status low/high, and input pin capabilities.
- Root F2 codec: vendor/device ID, revision ID, subordinate node count, power state, subsystem ID responses, converter synchronization, reset, group type, supported size/rates, stream formats, and power-state support.
- Stream blocks 0-15: repeated FIFO size control, latency counter control, worst-case latency, cumulative latency, and cumulative request count fields.
- Endpoint 0 F0 codec: converter and pin capability/control fields similar to the F2 endpoint, plus GTC counter delta/min/max fields. This block continues beyond the chunk boundary.

## Control Flow

There is no runtime control flow in this chunk. The effective control flow is imposed by downstream register access code that:

1. Selects a register address from a companion offset/header table.
2. Uses this chunk's `__SHIFT` and `_MASK` constants to compose or extract field values.
3. Performs MMIO or indexed-register reads/writes through AMDGPU/DCN helper routines.

For generated register headers like this one, incorrect constants alter downstream behavior silently at compile time rather than producing local control-flow failures.

## State Modeled

The macros model hardware state, not C state:

- ABM/PWM state for automatic backlight modulation, ambient/user levels, duty cycle, sampling cadence, luma/histogram measurements, lock/update-pending state, and readback synchronization.
- Legacy VGA state for indexed text/graphics timing, memory-map, cursor, palette, and mode-control registers.
- Azalia/HD-audio state for codec capabilities, stream format/routing, HDMI/DP audio metadata, pin configuration/sense, unsolicited responses, sink info, channel allocation, multichannel enables, latency counters, CRC diagnostics, and function-level power/reset/subsystem state.

Many fields are latched, status-like, or write-one-to-clear by hardware convention, but this header only names their bit positions and masks. Semantics such as read-only, write-clear, and required sequencing must be inferred from register programming documentation or driver call sites.

## Dependencies

Direct dependencies visible in this chunk are limited to the C preprocessor. The macros depend on:

- Matching register address definitions from sibling generated headers for DCN 3.0.1.
- AMDGPU/DCN register helper macros that expect `_MASK` and `__SHIFT` naming conventions.
- Hardware naming consistency across repeated ABM instances (`ABM1`, `ABM2`, `ABM3`), streams (`AZF0STREAM0`-`AZF0STREAM15`), audio descriptors, sink descriptions, and CRC channels.
- Downstream code preserving the intended integer width of constants with `L` suffixes.

No local includes or type dependencies are introduced in this range.

## Risks

- The chunk starts mid-register and ends mid-register; automated per-chunk analysis can miss paired fields unless adjacent chunks are consulted.
- Several ABM2/ABM3 fields retain `ABM1_` field names inside the register, e.g. `ABM2_DC_ABM1_*` and `ABM3_DC_ABM1_*`. This is likely hardware nomenclature, but it is easy to misread as a copy/paste bug when mapping instances.
- `ABM2_BL1_PWM_BL_UPDATE_SAMPLE_RATE` and similar instance-specific registers include `ABM1_HGLS_REG_LOCK` field names. Consumers should treat the literal generated names as authoritative unless a verified register-spec erratum says otherwise.
- Large repeated full-width result/data masks (`0xFFFFFFFFL`) provide no range checking; callers must know whether values are counters, packed fields, descriptors, CRCs, or opaque data.
- Legacy VGA fields are mostly 8-bit masks while the constants are C long literals. Register helpers must not accidentally write beyond the intended indexed byte.
- HD-audio capability and control fields use many small packed fields with similar names across F0/F2/input/output paths. A prefix mix-up can compile cleanly while programming the wrong endpoint or direction.
- Some fields indicate hardware synchronization (`*_REG_LOCK`, `*_UPDATE_PENDING`, `*_READ_IN_PROGRESS`, missed-frame clear bits, LPIB snapshot locks). Misordered writes in downstream code can lead to stale readback or missed frame updates, but no sequencing guard is present in this header.

## Unresolved Cross-Chunk References

- The definition of `ABM1_DC_ABM1_HG_MISC_CTRL` begins before line 44552; only its final update-pending and lock masks are in this chunk.
- The surrounding `ABM1` address-block header and earlier ABM1 control/PWM fields are outside this chunk.
- `AZF0ENDPOINT0_AZALIA_F0_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR10` begins at line 47198 and is incomplete at line 47200. Its masks and any following descriptor registers continue in the next chunk.
- Companion register address definitions, reset values, access attributes, and driver call sites are not visible here.
- The generated header may have parallel files for other DCN versions; compatibility differences cannot be resolved from this chunk alone.
