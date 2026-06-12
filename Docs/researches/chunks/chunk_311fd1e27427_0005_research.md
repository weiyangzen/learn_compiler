# Chunk Research: chunk_311fd1e27427_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_0_sh_mask.h`
Line range: 15240-17567

## Scope

This chunk is the final large slice of the DCE 11.0 generated shift/mask header. It contains only `#define` constants for register bit fields: every field is represented by a `<REGISTER>__<FIELD>_MASK` macro and a matching `<REGISTER>__<FIELD>__SHIFT` macro. There are no C functions, structs, enums, or executable statements in the requested range.

The range starts in the middle of the `DISP_INTERRUPT_STATUS_CONTINUE3` register fields and ends with the file-level include guard terminator `#endif /* DCE_11_0_SH_MASK_H */`.

## APIs And Data Defined

- Interrupt status continuation fields: `DISP_INTERRUPT_STATUS_CONTINUE3` through `DISP_INTERRUPT_STATUS_CONTINUE10`, covering CRTC4-6 vertical interrupts, CRTC5/6 events, DIGE/F/G and DIGLPA/B DisplayPort fast-training/video-stream-disable interrupts, HPD5/6, AUX5/6, GTC sync lock/error, DCRX/DCCG/DCI/DCO/WB/DCFE performance monitor interrupts, and continuation bits to chained status registers.
- DCO/DIG control fields: `DCO_MEM_PWR_STATUS*`, `DCO_MEM_PWR_CTRL*`, `DCO_CLK_CNTL*`, `DCO_POWER_MANAGEMENT_CNTL`, `DCO_SOFT_RESET`, `DIG_SOFT_RESET`, `DIG_SOFT_RESET_2`, stereo-sync selection, and DCO/DIG/DP debug index/data registers.
- DC I2C register fields: global `DC_I2C_CONTROL`, arbitration, interrupt control, software status, DDC1-DDC6 and DDCVGA hardware status/speed/setup, EDID detect control, read-request interrupts, transactions 0-3, and indexed data access.
- Generic I2C fields: generic control, interrupt, status, speed, setup, transaction, data, pin selection, and pin debug fields.
- BLNDV fields: blender control, stereo mode control, update locks/status, underflow interrupt, debug, and test debug registers.
- CRTCV fields: timing totals/blank/sync registers, v-total control/status, triggers, force-count, flow control, stereo, master enable/control, blank/interlace/status/counters, snapshots, update locks, test patterns, MVP in-band/status, color registers, vertical interrupts 0-2, CRC windows/data, static-screen detection, 3D structure, and GSL synchronization fields.
- XDMA fields: MC/PCIE client config, surface tiling, interrupts, clock gating, memory power/status, debug, page-gate controls, master/slave controls, local/remote/cache addresses, urgent controls, nack status, pipe/channel controls, dimensions, latency/performance measurement, and slave buffer/channel state.

These macros form a compile-time register-field API for C code that reads or writes memory-mapped AMD DCE 11.0 display registers. They are data definitions in the preprocessor namespace rather than runtime objects.

## Control Flow

There is no local control flow in this range. Control flow appears only in consumers that include this header and use the masks/shifts in register access helpers.

Typical consuming flow is:

1. Read or prepare a 32-bit register value through AMDGPU/DC register access code.
2. Clear a field with the `*_MASK` macro, or extract a field by masking and shifting right by the matching `*__SHIFT`.
3. Insert a field value by shifting left by `*__SHIFT` and masking with `*_MASK`.
4. Write the resulting value back to the hardware register, or branch on extracted status bits.

The interrupt-status continuation registers encode chained status scanning: high continuation bits such as `DISP_INTERRUPT_STATUS_CONTINUE4`, `...5`, `...6`, `...7`, `...8`, and `...10` indicate that software may need to inspect the next status register. The actual interrupt walk and dispatch logic is outside this chunk.

## State And Data Effects

- The header itself has no runtime state and performs no reads, writes, allocation, locking, or I/O.
- The macros describe hardware state fields. When used by driver code, they affect interpretation and programming of display hardware state including interrupts, power gating, soft resets, clock gating, I2C/DDC transactions, blender timing/update locks, CRTC scanout timing, CRC capture, static-screen detection, and XDMA transfers.
- Status-like fields include event/occurred bits, busy/active bits, power-state bits, NACK/error fields, frame/line counters, and FIFO/underflow indicators.
- Control-like fields include enable, mask, ack/clear, force, reset, soft-reset, timing, address, pitch, urgent-level, and interrupt-type bits.
- Many fields are paired control/status interfaces: for example interrupt blocks expose `*_OCCURRED`/`*_STATUS`, `*_ACK`/`*_CLEAR`, `*_MASK`, and `*_INT_TYPE`; reset and power blocks expose force/disable/state/transition fields.

## Dependencies

- The chunk depends on the rest of `dce_11_0_sh_mask.h` for the include guard opening and preceding register field definitions. The requested range includes the final include guard close.
- It is normally used alongside address-definition headers for the same ASIC register block, such as the matching DCE 11.0 register offset/header files under `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/`.
- Consumers are AMDGPU display and DC code that include generated ASIC register headers and use local register macros/helpers for field updates.
- The values are hardware ABI constants. Their correctness depends on the DCE 11.0 register specification and on consistency with any sibling generated headers that map register names to MMIO addresses.

## Risks And Invariants

- Mask/shift pairs must remain consistent. A wrong shift for a correct mask, or the reverse, causes silent field extraction/insertion errors.
- Register names encode hardware instances. Reusing a field from the wrong instance, such as DDC5 versus DDC6 or DIGE versus DIGF, would target the wrong interrupt or control bit.
- Several fields use high bits such as `0x80000000`; consumers must use unsigned 32-bit arithmetic or compatible macros to avoid signed interpretation bugs.
- Interrupt acknowledgement and clear fields are risky in consumers because write-one-to-clear or ack semantics can lose events if code clears unrelated bits or races hardware updates.
- Power, clock-gating, and soft-reset fields can destabilize display hardware if used without ordering constraints from the surrounding driver. This chunk provides bit layout only, not sequencing rules.
- DDC/I2C transaction count, data index, read/write, NACK, timeout, and arbitration fields must be coordinated with the I2C engine state machine. The macros do not enforce transaction ordering or bounds.
- Address and pitch fields in XDMA master/slave blocks include low/high address halves; consumers must preserve address-width assumptions and write ordering.

## Unresolved Cross-Chunk References

- The beginning of `DISP_INTERRUPT_STATUS_CONTINUE3` is before line 15240, so this chunk starts after earlier fields in the same register.
- Earlier chunks contain the include guard opening and many preceding DCE 11.0 mask/shift definitions that complete this generated header.
- Register address macros are outside this file or outside this line range; this chunk names fields but not their MMIO offsets.
- Driver functions that consume these macros for interrupt handling, I2C/DDC transactions, CRTC programming, BLNDV programming, and XDMA operation are outside the requested range.
- The generator or authoritative hardware specification for these constants is not visible in this chunk.
