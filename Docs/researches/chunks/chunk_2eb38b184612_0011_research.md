# Chunk Research: chunk_2eb38b184612_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_sh_mask.h`
Line range: 24970-27407

## Scope

This chunk is a generated AMD DCN 3.0.1 register shift/mask header slice. It contains preprocessor constants only: `#define` symbols naming register fields and their bit positions (`__SHIFT`) or bit masks (`_MASK`). There are no C declarations, functions, structs, enums, or executable statements in the requested range.

The range starts inside the `OTG2_OTG_UPDATE_LOCK` register definition: line 24970 provides only `OTG2_OTG_UPDATE_LOCK__OTG_UPDATE_LOCK_MASK`; the matching shift macro is at line 24969, outside this chunk. It then finishes the `OTG2` timing generator group, contains the full `OTG3` timing generator address block, moves through OPTC misc and perfmon register fields, covers DIO I2C and DIO misc fields, defines HPD0 through HPD3 fields, and ends in the middle of `DC_PERFMON16_PERFCOUNTER_STATE`: line 27407 is the last visible shift macro before the remaining shift and mask macros continue at line 27408 and later.

Visible address-block comments in this chunk are:

- `dce_dc_optc_otg3_dispdec` starting at line 25465.
- `dce_dc_optc_optc_misc_dispdec` starting at line 26291.
- `dce_dc_optc_optc_dcperfmon_dc_perfmon_dispdec` starting at line 26400.
- `dce_dc_dio_dout_i2c_dispdec` starting at line 26538.
- `dce_dc_dio_dio_misc_dispdec` starting at line 26948.
- `dce_dc_dio_hpd0_dispdec` through `dce_dc_dio_hpd3_dispdec` starting at lines 27172, 27220, 27268, and 27316.
- `dce_dc_dio_dio_dcperfmon_dc_perfmon_dispdec` starting at line 27364.

## APIs And Data Defined

The chunk exports register-field macro names that are consumed by AMD display register helper macros such as `FD_MASK(reg, field)`, `FD_SHIFT(reg, field)`, `REG_FIELD_MASK(reg, field)`, and `REG_FIELD_SHIFT(reg, field)`. These helpers concatenate a register and field name into the exact macro symbols defined here.

The visible slice contains 2,438 source lines, including 2,157 `#define` lines. Of the defines, 1,082 are shift macros and 1,075 are mask macros. The main macro families visible here are:

- `OTG2_*`: the tail of timing-generator 2 fields, including update lock, double buffering, master enable, blank color, vertical interrupts, CRC windows/data/signature masks, static-screen detection, 3D structure control, global sync lock, global controls, dynamic refresh-rate timing status/control, DSC start position, pipe update status, and spare register fields.
- `OTG3_*`: a complete timing-generator 3 group, including horizontal/vertical totals, blank/sync timing, trigger A/B controls, force-count, flow control, stereo state/control, status/readback/snapshot fields, interrupts, update locking, double-buffer status, blank color, CRC controls/windows/data, global sync lock, global controls, DRR, DSC position, and pipe update status.
- `DWB_SOURCE_SELECT`, `GSL_SOURCE_SELECT`, `OPTC_CLOCK_CONTROL`, `ODM_MEM_PWR_CTRL*`, `ODM_MEM_PWR_STATUS`, and `OPTC_MISC_SPARE_REGISTER`: OPTC-level source select, clock, memory power, memory power state, and spare register fields.
- `DC_PERFMON15_*`: full visible perfmon 15 counter control, counter state, perfmon control, interrupt/status/ack, current-value, high, and low register field macros.
- `DC_I2C_*`: DIO I2C control, arbitration, interrupt, software status, DDC1-DDC4 hardware status, DDC1-DDC4 speed/setup, four transaction descriptors, data FIFO/index fields, EDID detect control, and read-request interrupt fields.
- `DIO_*` and `DIG_SOFT_RESET`: DIO scratch registers, DIO memory power status/control, DIO clock gating/test-clock fields, power-management bits, digital front-end/back-end resets for DIGA through DIGG, HDMI RX status timer, and generic interrupt message/clear fields.
- `HPD0_*` through `HPD3_*`: hot-plug detect status, control, RX interrupt ack/enables, HPD timers, fast train delay/enable, and toggle filter delay fields for four HPD instances.
- `DC_PERFMON16_*`: the beginning of perfmon 16, including counter control, counter control 2, and the first half of counter-state shift fields.

## Control Flow

There is no direct control flow in this range. Runtime behavior is created when other AMD display code uses these macros to read, update, or test hardware registers.

The typical indirect flow is:

1. A DCN 3.0.1 source file includes `dcn_3_0_1_offset.h` for register addresses and this header for field layout.
2. Register helper macros concatenate symbolic register and field names into the shift/mask macros from this file.
3. Driver code builds read-modify-write values or extracts hardware status by applying the masks and shifts to MMIO register values.
4. Hardware-side state changes as a result: OTG timings and update locks control display timing behavior, I2C fields drive DDC/EDID transactions, HPD fields acknowledge or enable hotplug interrupts, and perfmon fields configure/display performance counter state.

Two direct include sites are visible outside this chunk: `display/dc/resource/dcn301/dcn301_resource.c` and `display/dmub/src/dmub_dcn301.c`. The DMUB path also uses `FD_MASK` and `FD_SHIFT` from `dmub_reg.h` to build field tables from these macro names.

## State And Data Effects

The chunk itself has no storage and mutates no state. Its values define the bit contract for hardware register access elsewhere.

Important state represented by the fields includes:

- OTG update state: lock bits, pending double-buffer updates, instantaneous update selection, vertical update/startup/ready parameters, GSL sync state, global control lock/state bits, and DRR timing interrupt/status bits.
- Display integrity/readback state: CRC control modes, CRC windows, CRC result fields, static-screen events, pixel readback, status-position, frame/vf/hv counts, snapshot fields, stereo state, and vertical interrupt controls.
- DIO I2C transaction state: software ownership/arbitration, queued-go suppression, abort bits, SW and DDC completion interrupts/acks/masks, SW error status, DDC hardware request/urgent/done state, EDID detection, transaction counts, data index, and read-request interrupts.
- DIO/HPD link-management state: DIO scratch values, light-sleep force/disable bits, clock gating, soft reset bits for DIG instances, HDMI RX status timer configuration, generic interrupt message/clear, HPD sense status, HPD interrupt polarity/enables/acks, connection/RX timers, fast-training delays, and HPD debounce delays.
- Perfmon state: counter event selection, counted value type, run/stop control, interrupt enables/status/acks, counter value read selectors, and current-value register fields for perfmon 15 and the first visible part of perfmon 16.

Because these are preprocessor constants, a wrong value does not fail locally; it changes the machine code generated in any consumer that uses the affected register field.

## Dependencies

- Register address definitions for the same symbolic register names are expected in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_offset.h`.
- SoC base offsets come from adjacent platform headers such as `vangogh_ip_offset.h` in the visible DCN301 include sites.
- Field access depends on token-concatenating helper macros, including `FD_SHIFT`/`FD_MASK` in `display/dmub/src/dmub_reg.h` and the broader AMDGPU `REG_FIELD_SHIFT`/`REG_FIELD_MASK` pattern.
- The register groups are mirrored across related generated headers for other DCN ASIC versions, so consumers often rely on common register-list macros while swapping the included offset and sh/mask header.
- Hardware semantics are external to this header: the chunk supplies bit positions and masks, not the ordering requirements, polling rules, or interrupt-clear protocols for the registers.

## Risks And Invariants

- The requested range is not a syntactically complete logical unit. It starts after the `OTG2_OTG_UPDATE_LOCK__OTG_UPDATE_LOCK__SHIFT` macro and ends before the rest of `DC_PERFMON16_PERFCOUNTER_STATE`, so cross-chunk merging must preserve adjacent macros.
- Shift and mask macros are coupled by exact naming. A typo in either the register prefix or field suffix breaks token-concatenation users at compile time, while a wrong numeric value can compile but touch the wrong hardware bits.
- Many fields are repeated across indexed instances (`OTG2`/`OTG3`, `HPD0`-`HPD3`, `DDC1`-`DDC4`, DIGA-DIGG, ODM_MEM0-11). Instance numbering and bit spacing are part of the ABI with generated register lists; reordering or normalizing names would break consumers.
- Several fields use high-bit masks such as `0x80000000L` and full-width masks such as `0xFFFFFFFFL`. Tools must preserve the literal values and suffixes to avoid signedness or width surprises in C expressions.
- Fields named with a trailing `MASK` inside the hardware name produce macro names like `*_MASK_MASK`; this is intentional in the generated convention and should not be deduplicated.
- Interrupt and ack fields are especially sensitive: HPD, I2C, vertical interrupt, perfmon, and DRR status/clear/ack masks often have write-one-to-clear or enable semantics defined by hardware. The header does not encode those semantics, so consumers must apply the right access pattern.
- Generated-header edits are high risk unless regenerated from the same ASIC register source and validated against matching offset headers and hardware documentation.

## Unresolved Cross-Chunk References

- The first visible line depends on line 24969 for the missing `OTG2_OTG_UPDATE_LOCK__OTG_UPDATE_LOCK__SHIFT` macro.
- The earlier `OTG2` address-block start and the first part of the `OTG2` register family are outside this range.
- `DC_PERFMON16_PERFCOUNTER_STATE` continues after line 27407 with additional counter-state shifts and all corresponding masks.
- The offset macros for every register in this range are in `dcn_3_0_1_offset.h`, outside this chunk.
- The code that decides when to program OTG, I2C, HPD, DIO, and perfmon registers is outside this header, mainly under AMD display DC, DCE/DCN, DIO, IRQ, DMUB, and resource modules.
- Hardware behavior for each bit field, including legal values for multi-bit fields and required sequencing around locks, resets, interrupts, and power gating, is not visible in this chunk.
