# Chunk Research: chunk_f2111a3b4d6f_0016

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`
Line range: 33233-35450

## Scope

This chunk is a late slice of the generated DCN 3.5.0 register shift/mask header. It contains 2,218 preprocessor definitions: 1,109 `__SHIFT` macros and 1,109 `_MASK` macros. There are no functions, structs, enums, storage definitions, executable statements, or include-guard boundaries in this range.

The visible API surface is the generated bitfield contract for several DCN display-output blocks: the tail of AFMT4 audio fields, DME4 metadata/memory control, DIG4 HDMI/TMDS/frontend/backend fields, DP4 DisplayPort main-link and secondary-packet fields, DCIO/UNIPHY routing and reset fields, and DC GPIO/DDC/HPD/AUX pad-control fields. The range starts inside `AFMT4_AFMT_AUDIO_INFO0`, so the first register's earlier shift and checksum mask definitions are in the previous chunk. It ends at the last `DC_GPIO_AUX_CTRL_1` mask before `DC_GPIO_AUX_CTRL_2` begins in the next chunk.

## APIs And Register Macro Surface

- The public interface is a set of macros named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` values are bit offsets within 32-bit hardware registers. `_MASK` values are already-positioned hexadecimal masks, usually `L`-suffixed.
- These macros are intended to be paired with DCN 3.5.0 offset/base-index definitions from `dcn_3_5_0_offset.h` and consumed by AMD display register helpers that paste register and field names into shift/mask symbols.

Major visible register groups:

- `AFMT4_*`: HDMI/DP audio formatter 4 fields for audio infoframe words, IEC 60958 channel status, audio CRC control/result, ramp-test controls, audio status and packet control, infoframe update/source selection, audio source selection, and AFMT memory power control.
- `DME4_*`: metadata engine control and memory-control fields, including HUBP requestor selection, engine enable, stream type, double-buffer pending/taken state, clear/disable bits, missed-transmission state, and DME memory power force/disable/state/default-low-power fields.
- `DIG4_*` HDMI/TMDS/frontend/backend fields: DIG source select, stereo sync, digital bypass, output CRC, test/random/static patterns, FIFO controls, HDMI metadata/audio/ACR/VBI/infoframe/generic packet controls, HDMI control/status, ACR N/CTS programming/status, backend control, TMDS control characters, sync patterns, DCBalancer control, and DIG version.
- `DP4_*`: DisplayPort link, pixel-format, MSA, video stream/timing, link framing, DPHY training/pattern/scrambling/CRC/fast-training, secondary-data packet control, audio M/N readback, MST/MSE allocation tables, MSO, DSC, metadata transmission, ALPM, generic stream packet controls 8-11, GSP double-buffer status, AUX-less ALPM controls, and DP database control fields.
- DCIO and PHY-routing fields: `DC_GENERICA`, `DC_GENERICB`, `DCIO_CLOCK_CNTL`, `DC_REF_CLK_CNTL`, `UNIPHYA/B/C_*`, `UNIPHYD/E_CHANNEL_XBAR_CNTL`, write-command delay, pinstraps, spare bits, intercept state, pattern generation, BL PWM frame-start display selection, GSL/genlock/swaplock pad controls, and `DCIO_SOFT_RESET`.
- GPIO/DDC/HPD/AUX pad fields: generic GPIO mask/A/EN/Y, DDC1-DDC5 and DDCVGA mask/A/EN/Y, GENLK mask/A/EN/Y, HPD mask/A/EN/Y, power-sequence output-vsync selection, pad-strength controls, `PHY_AUX_CNTL`, TX12 generic enables, and AUX/DDCVGA slew, spike-rejection, bias, resistor, RX, and comparator-selection controls.

## Control Flow

There is no local C control flow. The macros affect runtime behavior only when included by display driver code that performs MMIO register reads, writes, and field updates.

The hardware-side flows implied by the field names include:

- Audio formatter setup: program audio infoframes, IEC 60958 channel-status fields, packet-send controls, CRC/ramp test controls, FIFO-overflow acknowledgements, and AFMT memory power state.
- Metadata and packet flow: enable DME metadata transmission, observe double-buffer taken/pending/missed state, and program HDMI generic packets or DP secondary data packets with frame-update/immediate-update behavior.
- HDMI/TMDS output flow: configure HDMI keepout, scrambling, deep color, ACR packets, VBI/audio/infoframe packet generation, TMDS control symbols, DCBalancer, and DIG backend enablement.
- DisplayPort output flow: configure link/pixel format, video timing, MSA/VBID fields, DPHY training and test patterns, scrambling/CRC, fast training, MST/MSE scheduling, MSO, DSC, ALPM, AUX-less ALPM, and generic stream packets.
- DCIO/GPIO flow: select clock and UNIPHY routing, assert or release soft resets, control pinstraps/pattern generators, and manipulate DDC/HPD/generic GPIO pad direction, output enable, input state, slew, spike rejection, and drive strength.

Actual sequencing, locking, polling, interrupt handling, and legal value selection are outside this header.

## State And Data Effects

- The chunk itself has no mutable software state and performs no I/O.
- Its constants describe hardware register state used by consumers to construct or decode 32-bit MMIO values.
- Consumer writes can mutate AFMT audio packet state, DME metadata state, HDMI and DP packet-generation state, DIG/TMDS/frontend/backend state, DP link-training and MST/MSO/DSC/ALPM state, DCIO reset/clock/routing state, and GPIO/DDC/HPD/AUX pad state.
- Consumer reads can observe audio enable/HBR/FIFO-overflow flags, metadata pending/taken/missed flags, HDMI packet errors and AVMUTE, DIG FIFO reset/error/calibration status, DP CRC/fast-training/MSE/GSP/ALPM statuses, intercept state, GPIO input `Y` bits, HPD/DDC state, AUX pad wake/routing, and memory power state fields.
- Naming conventions mark some side-effect-sensitive fields: `_ACK`, `_CLR`, `_RESET`, `_RESET_DONE`, `_UPDATE`, `_DB_*`, `_PENDING`, `_STATUS`, `_MASK`, and `_FORCE` fields need the consuming code to respect hardware read/write semantics.

## Dependencies

- The matching register-offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_offset.h`; this chunk provides masks and shifts but not addresses.
- DCN 3.5.0 display code depends on generated register-table macros and MMIO helper conventions that combine offsets, masks, and shifts by symbolic register and field name.
- The semantic contract depends on AMD's generated ASIC register database or hardware documentation. This chunk exposes bit positions but not reset defaults, legal field values, access type, or write-one-to-clear behavior.
- Repeated instance prefixes are meaningful: `AFMT4`, `DME4`, `DIG4`, and `DP4` refer to display/audio/link instance 4, while the unnumbered DCIO/GPIO/UNIPHY macros describe shared routing and pad-control registers.
- GPIO/DDC/HPD consumers depend on lane and pin numbering conventions, including DDC1-DDC5, DDCVGA, HPD1-HPD6, AUX1-AUX6, and generic GPIO A-G fields.

## Risks And Invariants

- Exact generated-map fidelity is the main invariant. A wrong numeric shift or mask compiles cleanly but can program or decode the wrong hardware bits.
- Macro spelling is part of the API. Token-pasting helpers require exact register prefixes, field names, double-underscore separators, and suffixes.
- Shift/mask pairing must stay synchronized. This chunk has an even local count of 1,109 shifts and 1,109 masks, but the first visible register is still logically split by the chunk boundary.
- Some field names include `MASK` as part of the hardware field name, producing symbols such as `HDMI_ERROR_MASK_MASK` or interrupt mask fields that are not malformed duplicates.
- High-bit masks such as `0x80000000L` and full-width/multi-bit masks are intentional. Consumers should use the existing AMD register-helper arithmetic rather than assuming signed-safe plain integer behavior or single-bit fields.
- Repeated field layouts must remain instance-consistent. Accidentally mixing `DIG4`, `DP4`, `AFMT4`, or DME4 definitions with another instance would select the wrong physical block.
- Status, acknowledge, clear, reset, update, and double-buffer fields can have hardware side effects when written. This header cannot distinguish safe read masks from write-one-to-clear or latch-update semantics beyond the names.
- DC GPIO, DDC, HPD, AUX, and pad-strength masks touch board-facing pins. Incorrect values can break hotplug detection, EDID/DDC access, AUX reception, panel power sequencing, or signal integrity.

## Unresolved Cross-Chunk References

- Lines before 33233 contain the start of `AFMT4_AFMT_AUDIO_INFO0`, including its checksum shift/mask and other preceding AFMT4 audio packet control definitions.
- Lines after 35450 continue with `DC_GPIO_AUX_CTRL_2`, starting HPD pad slew/spike/bias controls that are not included here.
- Absolute register offsets, base indexes, and instance mappings must be resolved from `dcn_3_5_0_offset.h` and the DCN 3.5.0 register-list initializers.
- Runtime consumers that program these fields are outside this chunk, so packet, link-training, GPIO, reset, and power-management sequencing is inferred from field names and AMD register-header conventions.
- Legal values, reset defaults, field access type, and reserved-bit requirements are not represented by these masks and require hardware documentation or generated-register metadata outside this slice.
