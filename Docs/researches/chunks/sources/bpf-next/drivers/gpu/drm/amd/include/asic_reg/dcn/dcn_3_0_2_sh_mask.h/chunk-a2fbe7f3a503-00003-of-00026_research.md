## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h` (chunk)

This chunk is an ASIC register bitfield header for AMD Display Core Next 3.0.2. It provides `#define` constants of the form `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD__MASK`, which are the low-level ABI the DRM AMD display driver uses to pack/unpack MMIO register fields. There is no executable logic here; the value is in the exact register layout data.

**Purpose and important symbols**
- Large interrupt map coverage:
  - `DISP_INTERRUPT_STATUS_CONTINUE23/24/25` expose raw status bits for DCPG power events, DSC underflow/core errors, DMCUB mailbox/timer/GPINT events, MMHUBBUB warmup, and ABM2-5 events.
  - `*_INTERRUPT_DEST` registers route interrupts for many subblocks: `DCCG`, `DMU`, `DCPG`, `MMHUBBUB`, `WB`, `DCHUB`, `DPP`, `MPC`, `OPP`, `OPTC`, `OTG0..5`, `DIG`, `I2C_DDC_HPD`, `DCIO`, `HPD`, `AZ`, `AUX`, `DSC`.
- DMCUB programming interface:
  - Region mapping registers such as `DMCUB_REGION{0,1,2,4,5,6,7}_OFFSET`, `_TOP_ADDRESS`, plus `REGION3_CW0..7_*`, define memory windows, split low/high address fields, and per-window enable bits.
  - Runtime control/status includes `DMCUB_INTERRUPT_ENABLE/ACK/STATUS/TYPE`, `DMCUB_EXT_INTERRUPT_*`, `DMCUB_SEC_CNTL`, `DMCUB_MEM_CNTL`, inbox/outbox base/size/write/read pointers, timer registers, scratch registers, `DMCUB_CNTL`, GPINT data, fault addresses, and memory power control.
- Writeback / MMHUBBUB / VGAIF:
  - `MCIF_WB_*` covers writeback buffer manager control, per-buffer Y/C addresses, pitches, status, arbitration, P-state, watermark, VMID, and self-refresh behavior.
  - `MMHUBBUB_*` adds warmup sequencing, memory power, clock gating, soft reset, and client unit ID fields.
  - `MCIF_*` in the VGAIF block exposes latency counter and outstanding request counters.
- Perfmon blocks:
  - `DC_PERFMON3_*` and `DC_PERFMON4_*` define programmable perf counters and counter-off interrupt machinery for different display IP domains.
- HDA/Azalia:
  - `AZF0STREAM0..7_*`, `AZF0ENDPOINT0..7_*`, `AZ_CLOCK_CNTL`, and `AZALIA_CONTROLLER_CLOCK_GATING` expose audio stream/endpoint indexed register access and clock-gating controls.

**Dependencies and integration role**
- This header depends on matching register-offset headers elsewhere in the same ASIC family; these masks/shifts are only meaningful when paired with the correct register addresses.
- Integration is through AMD display driver register programming helpers that combine raw MMIO reads/writes with these bit positions. The repeated naming across instances (`OTG0..5`, `DSC0..5`, `HUBP0..7`, `STREAM0..7`, `ENDPOINT0..7`) indicates direct use in per-pipe/per-endpoint loops.
- Because this is ASIC-version-specific (`dcn_3_0_2`), it is part of the hardware compatibility boundary. Using it with another DCN revision would silently misprogram hardware.

**Risks**
- This chunk is purely declarative, so correctness risk is version mismatch and human misuse rather than algorithmic bugs.
- Many fields are split across low/high registers or share a register with enable bits, especially DMCUB region/window programming; callers must mask/shift carefully.
- Interrupt registers are dense and repetitive; confusing `STATUS`, `ENABLE`, `ACK`, `TYPE`, and `DEST` variants is an easy source of broken interrupt handling.
- The chunk is partial: it begins mid-definition and ends truncated at `AZALIA_AUDI`, so any interpretation should stay limited to the visible symbols.

**Study notes**
- Treat this file as generated register metadata, not handwritten policy.
- The most useful way to study it is by subsystem:
  1. Interrupt routing/status macros.
  2. DMCUB memory windows, mailboxes, and fault handling.
  3. MCIF/MMHUBBUB writeback path.
  4. Perfmon programming model.
  5. Azalia audio register indirection.
- When reading driver code against this header, look for patterns like “read-modify-write register,” “set field using mask/shift,” and per-instance loops over OTG/HUBP/DSC/stream/endpoint indices.
