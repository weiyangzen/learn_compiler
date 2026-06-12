# Chunk Research: chunk_9690004a93ec_0035

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`  
Line range: 81094-83476

## Scope

This chunk is a generated AMD DPCS 4.2.0 shift/mask header slice for `DPCSSYS_CR3` lane and raw-lane register fields. It contains preprocessor constants only; there are no C functions, types, allocations, loops, branches, or direct MMIO operations in this line range.

The slice starts mid-register at the mask half of `DPCSSYS_CR3_LANEX_DIG_TX_PWRCTL_TX_PWRUP_TIME_5` and ends mid-register while defining shift fields for `DPCSSYS_CR3_RAWLANEX_DIG_PMA_XF_RX_OVRD_OUT`. Within those boundaries it exports 2,121 `#define` constants across 263 visible register names.

## APIs and Exported Constants

The API surface is the generated register-field macro contract:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset for encoding or decoding a field.
- `<REGISTER>__<FIELD>_MASK`: bit mask for isolating a field.

The values are hardware ABI constants for register-helper macros such as `FD(...)`, `REG_SET`, `REG_UPDATE`, `REG_GET`, and related AMD display helpers. They do not define callable software APIs, but they are included by display resource code and paired with address constants from `dpcs_4_2_0_offset.h`.

Major exported register groups in this chunk:

- TX lane power/DCC/clock/test fields: tail masks for `TX_PWRUP_TIME_5`, DCC CR bank address/data, DCC DAC control/range/selection/ack/address, TX clock alignment FIFO/2UI shift controls, and TX LBERT mode/error-injection pattern controls.
- RX lane power and timing fields: `RX_PSTATE_P0`, `P0S`, `P1`, `P2` analog/digital enable bits, RX AFE/VREG/clock/fast-start timing, and RX reset/CDR/deserializer/VCO calibration enable/reset state fields.
- RX VCO calibration and CDR/DPLL fields: VCO calibration control, time, status, CDR control/status, DPLL frequency, and DPLL frequency bounds.
- RX adaptation fields: adaptation configuration registers `ADPT_CFG_0` through `ADPT_CFG_9`, reset/control, ATT/VGA/CTLE/DFE tap status, data/error slicer offsets, DAC selector controls, and adaptation CR bank address/data.
- RX statistic/match fields: load/mask/match control, statistic control, sample count, statistic counters `STAT_CNT_0` through `STAT_CNT_6`, calibration comparison clock control, extended match/control registers, and statistic stop.
- MPHY RX low-speed fields: PWM control, low-speed termination, and analog PWM clock-stable count.
- Digital analog override/status fields under `DPCSSYS_CR3_LANEX_DIG_ANA_*`: TX override, TX termination code override, TX equalization override, RX control/power/VCO overrides, RX calibration/DAC/AFE/scope/slicer/phase controls, analog status, RX termination overrides, MPHY overrides, signal-detect overrides, and TX DCC DAC overrides.
- Analog lane fields under `DPCSSYS_CR3_LANEX_ANA_*`: TX override measurement, TX power override, alternate bus/ATB controls, TX DCC DAC/control, TX termination/misc/reserved fields, RX clock/CDR/deserializer/slicer/power/squelch/calibration/ATB/force/reserved fields.
- Raw memory single-field descriptors: `DPCSSYS_CR3_RAWMEM_DIG_ROM_CMN0_B0_R0` and `RAM_CMN0_B0_R0`.
- Raw PCS cross-fabric fields under `DPCSSYS_CR3_RAWLANEX_DIG_PCS_XF_*`: TX/RX override-in and override-out controls, PCS input/output status, RX adaptation ack/FOM, transmitter pre/main/post direction controls, lane number, reserved registers, ATE override, RX EQ delta IQ override, TX/RX termination controls, RX EQ overrides, and RX phase-2 calibration.
- Raw FSM fields: FSM override control, memory address/status monitors, fast RX startup/adaptation/AFE/DFE/bypass/reference/IQ/power/VCO/continuous calibration flags, fast TX common-mode/RX-detect flags, common calibration MPLL/RCAL status, CR lock, TX DCC flags/status, OCLA, TX EQ update flag, and RX IQ phase offset.
- Raw IRQ control fields: reset-return request, RX reset/request/rate/pstate/adaptation IRQ status and clear bits, interrupt mask registers, lane mode IRQ, phase-2 calibration IRQs, loopback IRQ, DCC on-demand IRQ, and TX reset/request IRQ status and clear bits.
- Raw PMA cross-fabric fields at the end: lane MPLL override input/output, supervisor MPLL state override/input, TX override output, TX PMA ack input, and the first six shift fields of RX override output.

## Control Flow

There is no executable control flow in this chunk. Runtime control flow is indirect:

1. A DC resource or link module includes `dpcs_4_2_0_offset.h` and `dpcs_4_2_0_sh_mask.h`.
2. Register helper macros combine an address macro, a `__SHIFT`, and a `_MASK` to build read/modify/write or polling operations.
3. Hardware state changes occur in the DPCS block when callers program TX/RX power sequencing, calibration, adaptation, PCS/PMA overrides, IRQ masks/clears, or status probes.

In this repository, `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c` includes both the DPCS 4.2.0 offset and shift/mask headers. The exact symbols in this chunk are otherwise mostly referenced by generated headers and cross-generation copies rather than direct C call sites visible in this slice-level search.

## State

This chunk describes hardware register state, not software-owned state.

Key state represented by the exported fields:

- TX state: RX-detect timing, TX reset and serial-enable timing, DCC DAC bank/data/control/ack state, clock alignment settings, FIFO bypass, and TX LBERT test pattern state.
- RX power state: analog AFE, clock regulator, clock, deserializer, CDR, VCO frequency/calibration reset, continuous calibration, and digital clock enables for P0/P0S/P1/P2.
- RX calibration state: VCO calibration requests, reset/enable controls, timers, calibration done/fail/status fields, CDR lock/status, DPLL frequency value, and frequency bounds.
- Adaptation state: adaptation mode/configuration, reset, attenuation/VGA/CTLE/DFE tap results, even/odd DAC offsets, slicer levels, and adaptation DAC selector latches.
- Statistics state: match masks, match controls, statistic counters, sample counters, stop conditions, and calibration comparison clock controls.
- Analog and test state: override enable/value pairs for many TX/RX analog controls, termination codes, equalization taps, signal detect, VCO/power/calibration controls, alternate test bus selections, and analog status readbacks.
- PCS/PMA interface state: cross-fabric override enables/values, PCS input/output handshake/status, lane number, RX adaptation feedback, phase-2 calibration, TX/RX PMA request/reset/data/loopback override paths, and PMA ack inputs.
- FSM and IRQ state: fast-sequence flags, calibration and DCC status, CR lock, OCLA, TX EQ update, common calibration status, individual IRQ latches, clear bits, and mask bits.

Many registers are 16-bit field maps, with masks commonly ending at `0x0000FFFFL` or reserved high-bit masks such as `0x0000FFFEL`. Consumers need to preserve reserved bits unless the hardware specification explicitly requires writing them.

## Dependencies

Primary dependencies visible from this chunk:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h` supplies the corresponding register addresses, including `ixDPCSSYS_CR3_LANEX_DIG_RX_PWRCTL_RX_PSTATE_P0`, `ixDPCSSYS_CR3_RAWLANEX_DIG_IRQ_CTL_IRQ_MASK`, and `ixDPCSSYS_CR3_RAWLANEX_DIG_PMA_XF_TX_OVRD_OUT`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c` includes the DPCS 4.2.0 offset and shift/mask headers, making these constants available to the DC resource build.
- AMD display `reg_helper.h` conventions and local register-table macros use `__SHIFT`/`_MASK` pairs through `FD(...)`, `REG_*`, and similar helpers.
- Parallel generated headers for `dpcs_4_2_2`, `dpcs_4_2_3`, and `dcn_4_1_0` contain near-identical DPCSSYS CR3 field layouts. Those files are useful for drift checks but are not runtime dependencies of this specific header.

## Risks

- These macros are hardware ABI data. A wrong shift or mask can silently target the wrong bit, causing link training, PHY power sequencing, calibration, IRQ, or test-mode failures.
- The chunk begins and ends inside register definitions. Automated consumers of chunk reports must merge boundary context to avoid treating `TX_PWRUP_TIME_5` or `PMA_XF_RX_OVRD_OUT` as complete from this slice alone.
- Many fields are override enable/value pairs. Swapping enable and value masks can force unintended PHY behavior, especially for reset, request, loopback, data-enable, MPLL, VCO, or signal-detect paths.
- IRQ status and clear fields have similar names but different side effects. Using a clear mask while reading status, or writing a status bit as if it were a mask bit, can lose or wedge interrupt state.
- Power and calibration fields sequence analog hardware. Incorrect RX P-state, VCO calibration, CDR, DPLL, DCC, or PMA override masks can produce timing-sensitive failures that are difficult to debug from software logs.
- Reserved fields are explicitly exposed. Generic bit writes that do not mask values correctly may alter reserved hardware state.
- The header is highly repetitive across lanes and ASIC revisions. Copy-generation drift is plausible, and compile-time type checks will not catch semantically wrong bit assignments.

## Unresolved Cross-Chunk References

- Lines 81094-81098 contain only the `_MASK` half of `DPCSSYS_CR3_LANEX_DIG_TX_PWRCTL_TX_PWRUP_TIME_5`; its comment and `__SHIFT` definitions are in the previous chunk.
- Lines 83470-83476 contain only the first shift definitions for `DPCSSYS_CR3_RAWLANEX_DIG_PMA_XF_RX_OVRD_OUT`; remaining shift fields and all masks for this register continue in the next chunk.
- Address-block comments for the broader `dpcssys_dpcssys_cr3_dispdec`, lane, raw memory, raw PCS, raw FSM, IRQ, and PMA sections are outside or earlier than parts of this range. The offset header is required to pair these fields with actual register addresses.
- Runtime code deciding when to program DPCS CR3 lane fields is not visible in this chunk. The merged per-file or cross-file research should inspect the DC link/resource paths that include `dpcs_4_2_0_sh_mask.h`.
- Register definitions for other DPCS instances (`CR0`, `CR1`, `CR2`, `CR4`, etc.) are outside this slice; this report only covers the `CR3` portion visible in the requested range.
