# Chunk Research: chunk_f375300bc1c5_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`
Line range: 27459-29928

## Scope

This chunk is a generated AMD DCN 3.0.2 ASIC register shift/mask header segment. It contains preprocessor constants only: each register field is represented by a `__SHIFT` macro and a matching `_MASK` macro, with register comment headers such as `//OTG2_OTG_H_TOTAL` grouping fields by hardware register.

The range starts inside the `OTG1_OTG_STEREO_STATUS` register group, after the shift macros and at the first visible mask macro. It then completes the remaining `OTG1` OPTC/OTG field definitions, covers the complete `dce_dc_optc_otg2_dispdec` and `dce_dc_optc_otg3_dispdec` address blocks, and ends inside the beginning of `dce_dc_optc_otg4_dispdec` at `OTG4_OTG_VERT_SYNC_CONTROL`.

Visible prefix counts are approximately 497 `OTG1` defines, 716 `OTG2` defines, 716 `OTG3` defines, and 212 `OTG4` defines. `OTG2` and `OTG3` are complete repeated instances in this chunk; `OTG1` and `OTG4` are partial because of the chunk boundaries.

## APIs And Data Defined

The chunk exposes C preprocessor constants consumed by AMDGPU Display Core register programming code. It does not define functions, types, storage objects, or callable APIs.

Major visible register families include:

- Timing geometry: horizontal/vertical totals, blank intervals, sync A positions and controls, timing division, nominal/current status counters, frame/VF/HV counters, and count reset/repetition controls.
- Dynamic refresh and v-total control: `OTG*_OTG_V_TOTAL_*`, `OTG*_OTG_DRR_*`, set-v-total-min interrupt status, trigger windows, last-used v-total, and average-frame fields.
- Trigger and flow control: `TRIGA`, `TRIGB`, manual trigger bits, force-count-now control, flow-control source/polarity/granularity/status, and manual flow-control registers.
- Stereo and interlace: stereo force-next-eye, stereo status/control, 3D structure control, interlace enable/status/force-next-field, field number, stereo sync, and eye-selection fields.
- Snapshot and interrupts: snapshot status/control/position/frame, general OTG interrupt-control bits, vertical interrupt 0/1/2 position/control, vstartup/vupdate/vready global sync status, and DRR interrupt status.
- CRC and readback: CRC control/select/pending bits, CRC windows, CRC data outputs for channels 0-3, CRC mask registers, static-screen control, and pixel data readback fields.
- Update and synchronization: update lock, double-buffer pending/update mode fields, master update mode/lock, GSL control/windows/vsync gap, vupdate keepout, and global control 0-4.
- Miscellaneous OTG state: master enable, blank data color and extended color fields, clock control, DSC start position, pipe update status, request control, M-constant DTO phase/modulo, and spare register.

Each field macro follows the local naming convention:

- `OTGn_REGISTER__FIELD__SHIFT` gives the bit offset.
- `OTGn_REGISTER__FIELD_MASK` gives the already-shifted bit mask, usually with `L` suffix.

## Control Flow

There is no executable control flow in this range. Runtime behavior is created when other driver code uses these macros with AMD DC register access helpers to compose register values, extract status bits, clear sticky events, or poll hardware state.

The implicit flow visible from the macro groups is hardware-oriented:

1. Timing and DRR fields program the generated scanout counters and variable refresh boundaries.
2. Trigger, force-count, flow-control, GSL, and master-update fields coordinate update timing across OTG instances.
3. Interrupt/status fields expose events such as snapshot, vertical interrupt windows, vstartup/vupdate/vready, force-vsync-next-line, DRR timing updates, and v-total reach.
4. CRC/readback fields support diagnostics or validation by selecting CRC modes/windows and reading accumulated channel CRCs.
5. Stereo/interlace/3D fields alter or report field/eye sequencing.

Because this is a generated mask header, ordering is primarily declarative. The repeated `OTG2` and `OTG3` blocks are structurally aligned hardware instances rather than control-flow branches.

## State And Data Effects

The chunk itself mutates no state. Its constants describe hardware register bit layout and are intended to be used by code that reads or writes memory-mapped display controller registers.

State affected by consumers includes:

- OTG timing generator programming: total/blank/sync intervals, clock/reset/master enable, horizontal count behavior, and DSC start position.
- Display update synchronization: double-buffer pending bits, update locks, global/master update modes, vupdate keepout, GSL timing windows, and manual flow control.
- Event and interrupt state: enable/type/status/clear fields for snapshots, vertical interrupts, vstartup/vupdate/vready, DRR events, vsync nominal, and forced-vsync behavior.
- Diagnostics and validation state: CRC capture modes, selected CRC channels, CRC window bounds, static-screen detection, pixel readback, frame counters, and status counters.
- Mode-specific scanout state: interlace, stereo, 3D structure, field number, eye selection, blank color, and flow-control input state.

Several fields are status or pending bits (`*_STATUS`, `*_OCCURRED`, `*_PENDING`, `*_BUSY`, `*_CLOCK_ON`, `*_CURRENT_*`). Several others are control or clear/ack bits (`*_EN`, `*_CLEAR`, `*_ACK`, `*_MSK`, `*_TYPE`, `*_MODE`, `*_LOCK`). Correct caller behavior depends on the hardware semantics documented elsewhere, not in this generated header.

## Dependencies

This chunk depends on the surrounding generated header for include guards, earlier/later register blocks, and consistency with companion register address headers. The masks here are only useful when paired with register address definitions for the same DCN 3.0.2 ASIC block.

Downstream users are expected to be AMDGPU DC code that includes this file directly or indirectly, commonly through generated register list structures and helper macros that map register names, masks, and shifts into `REG_SET`, `REG_GET`, `REG_UPDATE`, or equivalent register-access operations.

The visible address blocks are:

- Continuing `OTG1` definitions from an earlier `dce_dc_optc_otg1_dispdec` block.
- `dce_dc_optc_otg2_dispdec`, starting at line 28027.
- `dce_dc_optc_otg3_dispdec`, starting at line 28853.
- `dce_dc_optc_otg4_dispdec`, starting at line 29679 and continuing past this chunk.

The repeated block layout implies dependency on a generator or hardware register database that emits the same field layout for each OTG instance with only the `OTGn` prefix changed.

## Risks And Invariants

- Chunk boundaries split register groups. The range begins after the `OTG1_OTG_STEREO_STATUS` shift macros but includes that register's masks; it ends immediately before `OTG4_OTG_STEREO_STATUS`.
- Positional and textual consistency across OTG instances is important. `OTG2` and `OTG3` are complete parallel blocks; `OTG4` should continue with the same sequence after this chunk.
- A mismatch between a `__SHIFT` and `_MASK` pair would cause incorrect field packing or extraction. Many fields use multi-bit masks such as `0x7FFF0000L`, `0x03000000L`, or `0xFFFFFFFFL`, so bit-width changes must be deliberate.
- Several macros encode write-one-to-clear or event-clear semantics by name, but the header cannot enforce access policy. Incorrect consumers may accidentally clear sticky interrupt/event state.
- Status, pending, and busy fields may be read-only in hardware, while neighboring enable/clear/mode fields are writable. The macro layer does not distinguish access type.
- Generated headers are high-risk to manually edit because downstream register structures and driver code often rely on exact names. Renaming one field breaks compile-time references; changing a value silently changes hardware programming.
- The `L` suffix and full-width constants such as `0xFFFFFFFFL` should be preserved to match the generator's expected integer type behavior in C preprocessing contexts.

## Unresolved Cross-Chunk References

- The beginning of `OTG1` is outside this chunk, including the `OTG1_OTG_STEREO_STATUS` comment and shift definitions immediately before line 27459.
- The continuation of `OTG4` is outside this chunk, starting with `OTG4_OTG_STEREO_STATUS` at line 29929.
- Other OTG instances, if present after `OTG4`, are not visible here.
- The companion register address definitions for these mask/shift macros are outside this chunk, likely in another generated `*_offset.h` or related ASIC register header.
- The driver code that consumes these macros and gives semantic meaning to register writes/reads is outside this chunk.
- The hardware register database or generation script that guarantees field layout parity across `OTG1` through `OTG4` is not visible in this source range.
