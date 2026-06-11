## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`

This chunk is a generated-style AMD DCN 3.1.4 register bitfield header. It defines `*_SHIFT` and `*_MASK` macros for display-core hardware registers, used by driver code to compose, extract, and acknowledge fields in MMIO register values. No functions, structs, or executable logic are visible here.

Important register groups visible:

- `DC_PERFMON0`, `DC_PERFMON1`, `DC_PERFMON2`: performance monitor control/status fields, including counter event selection, counted value type, stop/control selectors, run enable modes, interrupt enables/status/ack bits, counter value high/low fields, and read selectors.
- `DOMAIN*_PG_CONFIG` / `DOMAIN*_PG_STATUS`: display power-gating controls and status for domains `0-3` and `16-19`, with force-on, gate, desired power state, and FSM status fields.
- `DCPG_INTERRUPT_STATUS*` and `DCPG_INTERRUPT_CONTROL_*`: power-gating interrupt occurrence, mask, and clear fields for domain power up/down events.
- `DMU_*`, `DMCU_*`: Display Microcontroller Unit control, firmware address/checksum, RAM access, clock/memory power controls, scratch/communication registers, and extensive interrupt routing/status fields.
- `DMCU_INTERRUPT_*`: interrupt status, clear, host-enable, microcontroller-enable, and XIRQ/IRQ selection masks for ABM, static screen, vblank, power-gating, OTG timing, DCIO DPCS TX, and internal UC events.
- `DMCU_PERFMON_INTERRUPT_*`: routes perfmon counter interrupts from DMU, DIO, DCCG, HPO, HUBP, HUBBUB, DPP, WB, MMHUBBUB, MPC, OPP, OPTC, HDA, and DSC blocks.
- `DMCU_DPRX_INTERRUPT_*`: DisplayPort receiver interrupt status/clear and UC routing for MSA, VBID stream status toggles, vertical interrupts, SDP receipt, PHY error thresholds, AUX/I2C/CPU events, and message timeouts.
- `DC_GPU_TIMER_*` and beginning of `DISP_INTERRUPT_STATUS`: GPU timer read/start-position fields and display interrupt status bits.

Dependencies are implicit: these macros are intended to be paired with register address definitions and AMDGPU/DC helper macros elsewhere, likely read/write helpers that apply masks and shifts. This file itself has no includes or type dependencies in the visible chunk.

Integration role: it is ABI-adjacent hardware interface data. The exact numeric masks and shifts encode the DCN 3.1.4 register layout expected by the kernel DRM AMD display driver. Downstream code can use these constants to avoid hard-coded bit positions when programming display power, microcontroller firmware loading, interrupt routing, performance counters, and display timing/debug paths.

Risks:

- Any wrong mask or shift can silently program the wrong hardware bit, causing display hangs, missed interrupts, broken power management, or invalid perf counters.
- Many clear/status pairs intentionally share the same bit position and mask, for example `*_OCCURRED` and `*_CLEAR`; callers must know whether a register is read-status, write-one-to-clear, or read-modify-write safe.
- Repeated field patterns across domains and blocks make copy/paste errors hard to spot.
- Some domain ranges differ by register family: power-gating config covers visible domains `0-3` and `16-19`, while DMCU interrupt continuation fields include domains `6-21`; code must use the correct register bank.
- `L`-suffixed constants are long integer literals; consumers should avoid sign/width assumptions and use appropriate unsigned register types.

Study notes:

- Treat this as hardware contract data, not normal application code.
- Learn the naming convention: `REGISTER__FIELD__SHIFT` gives bit offset, `REGISTER__FIELD_MASK` gives positioned mask.
- For setting fields, callers typically clear `FIELD_MASK`, then OR `(value << FIELD__SHIFT) & FIELD_MASK`.
- For interrupt handling, distinguish status, enable/mask, route-to-UC, XIRQ/IRQ select, and clear fields; they often have parallel names but different semantics.
- Because this is a partial chunk, register addresses, include guards, license/header metadata, and later `DISP_INTERRUPT_STATUS` fields are not visible here.
