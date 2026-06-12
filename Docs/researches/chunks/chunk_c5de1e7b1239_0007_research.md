# Chunk Research: chunk_c5de1e7b1239_0007

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_3_sh_mask.h`
Line range: 14933-17348

## Scope

This chunk is a generated AMD DCN 3.0.3 register shift/mask header slice. It contains preprocessor constants only: each register field is exposed as a `__SHIFT` macro and a matching `__MASK` macro. There are no C functions, structs, runtime branches, or direct register accesses in this range.

The chunk starts in the middle of `OTG0_OTG_GLOBAL_SYNC_STATUS`, then finishes the visible tail of OTG0 output timing generator definitions. It then covers the full visible `dce_dc_optc_otg1_dispdec` block, OPTC miscellaneous controls, two DC performance monitor blocks, DIO I2C/DDC registers, DIO clock/power/reset controls, HPD0/HPD1 hot-plug registers, DP AUX0 control/status/PHY/GTC-sync registers, and ends partway through DP AUX1 at `DP_AUX1_AUX_INTERRUPT_CONTROL`.

## APIs and Macro Surface

The public interface in this chunk is the macro namespace consumed by AMDGPU display code through register helper macros. Each field has this shape:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset for packing or extracting a field.
- `<REGISTER>__<FIELD>_MASK`: bit mask for the same field.

Important register groups exposed here:

- `OTG0_*`: tail definitions for global sync status, master update lock, GSL control/windows, VUPDATE keepout, global update controls, DRR timing controls, DTO constants, DSC start position, pipe update status, and spare register.
- `OTG1_*`: full timing generator field set for horizontal/vertical totals, blanking, sync, triggers A/B, force-count, flow control, stereo, interlace, status/readback, counters, snapshots, interrupts, update locking, double buffering, blank color, vertical interrupts, CRC windows/data, static screen detection, 3D structure, GSL, master update mode, clock control, startup/update/ready parameters, global sync, DRR, DTO, request control, DSC, pipe update, and spare register.
- `DWB_SOURCE_SELECT`, `GSL_SOURCE_SELECT`, `OPTC_CLOCK_CONTROL`, `ODM_MEM_PWR_*`, `OPTC_MISC_SPARE_REGISTER`: shared OPTC selection, clock, ODM memory power, and spare fields.
- `DC_PERFMON10_*` and `DC_PERFMON11_*`: performance counter event selection, counted value selection, increment/run modes, interrupt control/ack bits, counter state multiplexing, read selectors, high/low counter values, and current-value interrupt status.
- `DC_I2C_*`: software I2C control, arbitration between SW/DMCU users, interrupt status/ack/mask fields for SW and DDC engines, SW/HW status, DDC1/DDC2 speed/setup, transaction descriptors, data window, EDID-detect control, and read-request interrupt fields.
- `DIO_*` and `DIG_SOFT_RESET`: scratch registers, DIO memory power status/control, DIO/DIG/AFMT/TMDS clock gates, power-management reset/busy fields, front-end/back-end soft resets for DIGA through DIGG, HDMI RX status timer, and generic interrupt message/clear.
- `HPD0_*` and `HPD1_*`: hot-plug detect sense/status, interrupt ack/polarity/enable, RX interrupt handling, connection timers, fast-training delays/enables, and toggle filter delays.
- `DP_AUX0_*`: AUX enable/reset/mode/HPD selection, SW transaction control, AUX register arbitration, interrupt controls, SW/LS status, SW/LS data FIFOs, DPHY TX/RX timing/status controls, GTC sync control/error/controller/status, and AUX PHY wake control.
- `DP_AUX1_*`: beginning of the second AUX block, covering AUX control, SW control, arbitration, and the first part of interrupt control.

## Control Flow

There is no executable control flow in this chunk. Control behavior is implicit in the hardware state machines represented by register fields:

1. OTG fields describe display timing programming and status observation: totals, blanking, sync pulses, trigger routing, interlace/stereo state, vertical interrupts, CRC capture, static screen detection, update locks, and DRR/VUPDATE sequencing.
2. OPTC/ODM/DIO fields configure shared display output routing, clock gates, memory light-sleep controls, soft resets, and power-management state.
3. I2C/DDC fields model a transaction sequence: request register ownership, program DDC speed/setup and transaction slots, write/read data, start with `DC_I2C_GO`, then observe/ack done, abort, timeout, NACK, EDID-detect, or read-request interrupt fields.
4. HPD fields model hot-plug detection: enable HPD, configure debounce/toggle/fast-train timers, observe sense/status bits, and ack HPD or RX interrupts.
5. DP AUX fields model AUX ownership and transaction flow: enable/reset AUX, arbitrate SW or DMCU register access, program SW or link-service requests, inspect done/timeout/overflow/NACK/error states, tune AUX DPHY timing, and manage GTC synchronization and PHY wake state.

Any actual sequencing, polling, delay, lock, or interrupt handling is implemented outside this header by code that writes/reads the registers using these constants.

## State

This chunk defines constants for state stored in display hardware registers. It does not allocate memory or mutate software state.

Visible hardware state categories include:

- Timing state: OTG totals, blanking ranges, sync positions, current HV positions, frame/VF counts, field/stereo status, snapshot status, and DRR-selected totals.
- Update/lock state: OTG update lock, global/master update lock, double-buffer enable/update-pending bits, VSTARTUP/VUPDATE/VREADY events, VUPDATE no-lock state, and pipe update pending flags.
- Interrupt state: OTG vertical/global/DRR interrupts, perfmon counter interrupts, I2C/DDC interrupts, HPD/RX interrupts, HDMI RX status timer, generic DIO interrupts, and AUX SW/LS/GTC sync interrupts.
- Counter/diagnostic state: CRC data and masks, perfmon counter values/state, pixel data readback, scratch registers, AUX TX/RX state, and GTC sync controller state.
- Power/clock/reset state: OPTC and DIO clock gates, ODM/DIO memory power controls/status, DIG soft reset fields, and DIO power-management reset/busy fields.
- Link/sideband state: I2C/DDC transaction/status fields, HPD status/timers, AUX data windows, AUX DPHY timing/status, and AUX GTC sync status.

Many fields are single-bit control/status bits, while packed fields commonly use 2-bit, 3-bit, 5-bit, 8-bit, 10/11/15/16-bit, or full 32-bit masks. Several status/ack/clear naming patterns indicate write-one-to-clear or ack-style hardware semantics, but those semantics are not encoded by the macros themselves.

## Dependencies

This header slice depends on the surrounding generated AMD register header ecosystem:

- Register address macros are expected to come from companion address headers for `dcn_3_0_3`, not from this `_sh_mask.h` file.
- Callers normally combine these `__SHIFT` and `_MASK` definitions with AMDGPU/DC register helper macros such as field pack/extract/read/write helpers elsewhere in the driver.
- The chunk assumes the same generated naming scheme as adjacent DCN register headers: register instance prefixes such as `OTG0`, `OTG1`, `HPD0`, `HPD1`, `DP_AUX0`, and `DP_AUX1` must align with address definitions and runtime instance mapping.
- Hardware block ownership is external: OPTC/OTG, DIO, HPD, AUX, DMCU, and perfmon driver code must decide when fields may be programmed and how to serialize access.
- The semantics of enumerated field values are not present here; they must come from hardware specs, driver code, or adjacent generated documentation.

## Risks and Edge Cases

- The chunk boundaries split registers. Line 14933 starts after the first `OTG0_OTG_GLOBAL_SYNC_STATUS` shift definitions, and line 17348 stops before the rest of `DP_AUX1_AUX_INTERRUPT_CONTROL` and following AUX1 status fields. A per-file analysis must merge adjacent chunks for complete register definitions.
- Similar registers across instances are easy to mix up. `OTG0`/`OTG1`, `HPD0`/`HPD1`, and `DP_AUX0`/`DP_AUX1` have parallel fields but different register instances; using the wrong prefix can program the wrong hardware block.
- Several macros contain repeated words from generated names, such as `*_MASK_MASK` for fields whose field name ends in `MASK`. This is expected but can confuse manual searches and code generation.
- Some fields share the same bit position and mask under alternate names. For example, AUX arbitration exposes request and pending aliases for SW/DMCU ownership. Consumers must understand whether a name is command-like or status-like before writing it.
- Ack, clear, status, and interrupt-enable fields coexist in the same register definitions. Incorrect read-modify-write handling could clear pending hardware events or leave interrupts masked/unmasked unexpectedly.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` use `L` suffixes. Code using signed intermediate types or narrow integer types could mishandle these values.
- Packed timing fields often use 11-bit or 15-bit masks. Values derived from display modes must be range-checked by callers; these macros do not prevent truncation.
- Power, clock gate, and reset fields are safety-sensitive. The header does not encode ordering constraints around enabling clocks, forcing light sleep, asserting DIG resets, or accessing AUX/I2C while blocks are powered down.
- Perfmon and AUX status registers include many status/ack pairs. Polling loops and interrupt handlers in other files must avoid races between status reads and ack writes.

## Unresolved Cross-Chunk References

- The complete `OTG0_OTG_GLOBAL_SYNC_STATUS` definition begins before line 14933, including earlier `VSTARTUP` and `VUPDATE` shift macros.
- The complete `DP_AUX1_AUX_INTERRUPT_CONTROL` definition continues after line 17348, followed by AUX1 status/data/DPHY/GTC fields that likely mirror `DP_AUX0`.
- Register address definitions for every macro in this chunk are outside this file or outside this line range.
- Driver call sites that consume these fields are outside the chunk; this report cannot determine which macros are actually used by DCN 3.0.3 runtime paths.
- Enumerated meanings for fields such as trigger source selections, clock selections, perfmon event selections, AUX controller states, and I2C status codes are not defined here.
- Adjacent chunks are needed to confirm whether the same pattern continues for additional OTG, HPD, AUX, or DIO instances beyond those visible here.
