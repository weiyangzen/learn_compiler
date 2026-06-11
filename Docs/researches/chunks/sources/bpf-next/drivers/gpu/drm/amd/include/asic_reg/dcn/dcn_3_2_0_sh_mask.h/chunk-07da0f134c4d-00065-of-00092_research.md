## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.2 register bitfield header. It defines `#define` constants for `_SHIFT` and `_MASK` values used to encode/decode 16-bit hardware register fields for C20 PHY CR3 common/supervisor digital blocks. There is no executable logic here; the file is ABI-adjacent hardware interface data for DRM AMDGPU display code.

Important symbol families visible:

- `C20_PHY_CR3_SUP_DIG_*`: supervisor digital PHY registers for reference clock control, MPLLA/MPLLB configuration, SSC/fractional spread-spectrum controls, HDMI clock division, analog transfer/status, RTUNE calibration, level/termination offsets, and power-up timing.
- `*_OVRD_IN`, `*_OVRD_OUT`: override value and override-enable bitfields. These are risky because setting both value and enable bits can force hardware behavior outside normal sequencing.
- `*_ASIC_IN`, `*_ASIC_OUT`: packed software/hardware interface fields for default ASIC-provided control and status.
- `MPLLA` and `MPLLB`: two PLL/control paths. MPLLA has bandwidth, LC frequency select, div16.5, tune, skip-cal, and power FSM fields; MPLLB includes UPLL, HDMI dividers, VCO, calibration DAC, lock/status, and analog controls.
- `SSC_*`, `FRAC_*`, `*_FRAC_UPDATE`: fractional PLL and spread-spectrum fields split across multiple registers, commonly using LSB/MSB pairs such as `SSC_STEP_SIZE_15_0` plus `SSC_STEP_SIZE_20_16`.
- `RAWCMN_DIG_*`: common raw digital control/status registers, context config, ATE ALU registers, firmware/config status, SRAM/AON controls, recalibration bank selection, and persistent tune/RTUNE values.
- `AON_*`: always-on domain controls for SRAM, MPLL tune banks, power-gating overrides, force/ack handshakes, firmware version, and recalibration state.

Dependencies are implicit rather than expressed through includes in this chunk. These macros are meant to be consumed by AMDGPU/DCN register access helpers that combine register addresses from companion `*_offset.h`/`*_shift.h`-style headers with field masks/shifts. The constants assume C preprocessor use and numeric integer masks with `L` suffixes, mostly 16-bit-wide values.

Integration role: this header lets display driver code perform read-modify-write operations on specific hardware fields without hard-coded literals. It is especially relevant to display PHY bring-up, PLL programming, HDMI clocking, firmware/SRAM sequencing, analog calibration, RTUNE termination calibration, and low-power/always-on state transitions.

Risks and gotchas:

- The chunk starts mid-file and ends mid-token (`C20_PHY_CR3_RAWCMN_DIG_AON_SRAM_BOC_A`), so this is only a partial view.
- Many fields are reserved but still receive masks; driver code should avoid writing reserved bits unless explicitly required by hardware documentation.
- Multi-register values must be assembled carefully, especially SSC peak/step and fractional numerator/denominator/remainder fields.
- Override-enable naming is easy to misuse: value fields alone may do nothing unless the matching `*_OVRD_EN` bit is set.
- MPLLA/MPLLB fields are similar but not identical; copying masks between them can silently program wrong bit positions.
- All visible masks are 16-bit shaped. Call sites must preserve surrounding register bits during writes and use the matching shift/mask pair.

Study notes: read this file as a register map, not as business logic. Group symbols by prefix before studying individual fields: supervisor clock/PLL controls, ASIC interface mirrors, RTUNE/calibration, analog transfer controls, raw common context config, and always-on persistence/power-gating. The companion address header is needed to know where these fields live; this chunk only says how bits are packed inside each register.
