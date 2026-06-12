# Chunk Research: chunk_06da5ec878cc_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_10_0_sh_mask.h`
Line range: 1-4130

## Scope and Role

This chunk is the opening portion of the generated AMD DCE 10.0 register field mask/shift header. It contains the license, include guard `DCE_10_0_SH_MASK_H`, and preprocessor constants for bit masks and bit shifts used by the AMDGPU DRM display code when reading or programming DCE registers.

The chunk contains no functions, structs, enums, inline code, or executable control flow. Its API surface is the macro namespace itself: every field is exposed as a pair of `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` constants. Register address definitions are not in this file; this header supplies only bitfield extraction/insertion metadata.

## Visible APIs and Macro Families

- Lines 27-130 define display pipe power-gating and DC power-gating control/status fields: `PIPE0_PG_*` through `PIPE5_PG_*`, `DC_IP_REQUEST_CNTL`, `DC_PGFSM_*`, `DC_PGCNTL_STATUS_REG`, and DCPG debug index/data registers.
- Lines 131-401 define backlight PWM/ABM1 fields: BL1 PWM levels, ABM enable/source selection, ACE slope/offset/threshold registers, histogram/luma statistic fields, ABM sample-rate controls, ABM histogram result registers, overscan pixel values, master locks, and ABM debug access.
- Lines 403-1165 define CRTC/DCFE display timing, status, interrupt, sync, CRC, test-pattern, snapshot, stereo, static-screen, global-swap-lock, master-update, and debug fields. These include horizontal/vertical totals, blanking, sync A/B, vtotal min/max, trigger A/B controls, frame/count readbacks, vertical interrupt positions, and external timing sync loss/status controls.
- Lines 1167-1309 define DAC fields: enable/source select, CRC controls and signatures, sync tristate, autodetect configuration/status/interrupts, forced output, powerdown, comparator output, DAC power control, FIFO status, and DAC test debug registers.
- Lines 1311-1433 define generic performance counter/perfmon masks and shifts for event selection, counter state, interrupt status/ack, high/low values, and perfmon test debug registers.
- Lines 1435-1901 define DCCG clock and timing fields: reference/DP reference clock controls, AVSYNC/GTC/DS DTOs, DCCG debug, SMU interrupt glue, DAC/DVO clock enables, DCCG gate disable bits, CGTT delay registers, resync controls, micro/millisecond time bases, DISPCLK ramp controls, DCCG perfmon, CRTC0-5 pixel-rate controls, DP DTO phase/modulo pairs, DCCG soft resets, symbol-clock force controls, DVO clock skew controls, audio DTOs, and DCCG test clock/debug fields.
- Lines 1903-2067 define PLL/CPLL reserved macro-control words plus `DENTIST_DISPCLK_CNTL` and DC debug bus/output selection fields.
- Lines 2069-2625 define DMIF/MCIF/DCI memory-interface fields: address configuration, request/burst/underflow controls, arbitration controls, VMID fields, urgency override, MCIF write-combine, interface NACK status, RBBMIF timeout/status controls, DCI memory power status/control, DCI clock gating, DCI soft reset, and DCI debug access.
- Lines 2627-3409 define pipe DMIF buffer allocation, generic DC clock outputs, pad external signal selection, DC GPIO debug, UNIPHY A-G link/channel crossbar controls, UNIPHY impedance calibration, AUX/DCIO impedance calibration, pinstrap/DVO data config, LVTMA power sequencing and backlight PWM, DCIO GSL controls, GPU timer read/start-position fields, DCIO clock/debug/soft reset/DPHY selection, and DCIO debug data registers.
- Lines 3411-4130 define the start of the GPIO and pad-control section: DCIO debug registers, generic GPIO mask/A/EN/Y fields, DVO data GPIO fields, DDC1-DDC6/DDCVGA fields with AUX mode/polarity and drive strength bits, sync/genlock/HPD/power-sequence GPIO fields, pad strength controls, PHY AUX controls, I2C pad controls, DVO strength/vref/skew controls, DAC reserved macro words, and the first two UNIPHY reserved macro words.

## Control Flow

There is no C control flow in this chunk. The effective usage flow occurs in downstream code:

- Callers include this header alongside matching DCE 10.0 register offset headers.
- A field write is built by shifting a value by `*_SHIFT`, masking with `*_MASK`, and merging it into a register value.
- A field read masks a register value with `*_MASK` and shifts it back by `*_SHIFT`.
- Multi-register state transitions are implied by the register groups, such as lock/update-pending bits for ABM/BL/CRTC double-buffered registers, clear/ack bits for interrupts and NACK statuses, and enable/status pairs for clock, power, and reset controls.

## State Represented

- Power state is represented for pipes, DCFE/DCI memories, DCI/DCIO/DCCG soft resets, and clock-gating controls.
- Display timing state is represented by CRTC horizontal/vertical totals, blanking, sync, counters, vblank/update status, stereo, CRC windows, external timing sync, static-screen, GSL, and snapshot fields.
- Backlight/ABM state is represented by PWM level registers, ABM enable/source fields, adaptive contrast enhancement parameters, histogram/luma outputs, sample-rate controls, missed-frame flags, and register-lock bits.
- Memory-interface state is represented by DMIF/MCIF buffer allocation, arbitration, VMID, tiling/address configuration, urgency, NACK, timeout, and memory-power control/status fields.
- IO/link state is represented by UNIPHY link and lane controls, impedance calibration, AUX/DDC modes, HPD and sync GPIOs, LVTMA panel power sequencing, DVO pad strength/skew/vref, and DCIO debug/soft-reset fields.

## Dependencies

- The macro names depend on the generated DCE 10.0 register naming convention and must match the corresponding register-offset header for `dce_10_0`.
- Downstream AMDGPU display code depends on the `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` pairing convention for read-modify-write helpers.
- This chunk depends only on the C preprocessor; it has no includes and introduces no type or symbol dependencies beyond the include guard.
- Semantic meaning for many fields depends on AMD display hardware documentation or adjacent generated headers. For example, values for selector fields such as `*_SOURCE_SELECT`, `*_MODE_SEL`, `*_CLK_SEL`, `*_FRAME_START_DISP_SEL`, and `*_XBAR_SOURCE` are not enumerated here.

## Risks and Invariants

- The header is generated-style hardware metadata. Changing a numeric mask or shift can silently misprogram hardware registers, affecting display timing, clocking, power gating, memory fetch, GPIO/DDC/AUX, or panel sequencing.
- Every usable field should appear as a mask/shift pair. Downstream helpers typically assume both macros exist and share the same base name.
- Many register field names contain `MASK_MASK`, such as GPIO mask fields and perf-counter mask fields. This is intentional naming from a field named `*_MASK`, not a duplicated typo.
- Several fields are clear/ack/status/update-pending bits. Treating those as normal persistent configuration bits in caller code can clear interrupts, acknowledge errors, or race with hardware double-buffer updates.
- Numerous control fields are repeated across pipes, links, DDC pads, and CRTC instances. Copy/paste mistakes between instance numbers would compile cleanly because the macro forms are nearly identical.
- Full-width `0xffffffff` masks and high-bit masks such as `0x80000000` require unsigned-aware use in callers to avoid sign-extension or promotion surprises in hand-written expressions.
- Reserved macro-control registers expose full-width masks but no semantics. They should not be treated as ordinary configurable feature registers without cross-checking hardware documentation.

## Unresolved Cross-Chunk References

- The file continues after line 4130. The visible chunk ends at `UNIPHY_MACRO_CNTL_RESERVED1`; additional UNIPHY, digital encoder, audio, HDMI/DP, and other DCE field groups may continue in later chunks.
- Register offsets, register block base addresses, and any helper macros/functions that consume these masks are outside this chunk.
- Enumerated meanings for selector/mode fields are not present here and must be resolved from hardware documentation or other AMDGPU headers/source.
- Any duplicated patterns across DCE versions cannot be validated from this chunk alone; comparing `dce_10_0_sh_mask.h` against adjacent DCE generation headers would be a separate cross-file task.
