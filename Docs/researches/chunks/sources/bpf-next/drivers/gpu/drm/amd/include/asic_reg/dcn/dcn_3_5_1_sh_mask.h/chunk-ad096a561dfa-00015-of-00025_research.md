## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`

This chunk is a generated-style AMD DCN 3.5.1 ASIC register bitfield header. It defines C preprocessor constants for hardware register field shifts and masks, primarily for display pipeline instances `DP2`, `DIG3`, `DP3`, `VPG3`, `VPG4`, `AFMT3`, `AFMT4`, and `DME3`. The visible content is data-only: no functions, structs, enums, or executable logic.

Important symbol patterns:

- `*_SHIFT` gives the bit offset for a hardware register field.
- `*_MASK` gives the corresponding bit mask, usually 32-bit hex values with `L` suffix.
- Prefixes encode hardware blocks/instances:
  - `DP2_*`, `DP3_*`: DisplayPort link, stream, secondary packet, MSO, DSC, ALPM, MSA, DPHY, MSE, metadata controls.
  - `DIG3_*`: digital front/back end, HDMI, TMDS, CRC, FIFO, packet generation, DB control.
  - `VPG3_*`, `VPG4_*`: generic packet and infoframe storage/update controls.
  - `AFMT3_*`, `AFMT4_*`: audio formatter, HDMI/DP audio packet, infoframe, channel status, CRC, ramp/test controls.
  - `DME3_*`: display metadata engine control and memory power fields.

The visible register areas cover several major display functions: DisplayPort video stream enable/status, MSA timing fields, secondary data packet enable/send/status, GSP packet scheduling, MSO secondary packet replication, DSC mode, ALPM/AUX-less ALPM sleep/wakeup control, DPHY training/FEC/scrambler/CRC/MST controls, MSE slot allocation, HDMI generic/audio/video packet controls, TMDS test/control patterns, VPG generic packet byte access, and AFMT audio channel/status/control fields.

Dependencies are implicit: this header is meant to be included by AMD DRM display code that already knows the register addresses and uses these masks/shifts with register read-modify-write helpers. The naming suggests companion address headers and macro helpers elsewhere, but this chunk only exposes constants. It has no direct dependency declarations or include directives in the visible slice.

Integration role: these constants are ABI/binary-tooling-relevant because they encode the hardware programming contract. Driver code uses them to pack/unpack fields in MMIO register values. Any mismatch between mask, shift, and actual silicon specification can cause incorrect display link training, packet timing, audio output, power-state transitions, or metadata transmission.

Risks and cautions:

- The chunk begins mid-definition (`NABLE__SHIFT`), so the first visible line is incomplete and should not be treated as a standalone symbol.
- Many fields are repeated across instances (`DP2`/`DP3`, `VPG3`/`VPG4`, `AFMT3`/`AFMT4`) with identical layouts. Copy-generation errors would be easy to miss visually.
- Masks such as `*_MASK_MASK` are legitimate names from fields ending in `MASK`; avoid “simplifying” them.
- Multi-bit fields require both mask and shift. Using only the mask without shifting values into position would silently program wrong bits.
- Status, pending, ack, clear, and disable fields are adjacent in many registers; confusing write-one-to-clear-style names with status bits is a likely integration hazard.
- This file should normally not be manually edited unless regenerating from an authoritative register database.

Study notes: read this as a hardware map, not algorithmic code. Group symbols by prefix and register basename, then pair each `__FIELD__SHIFT` with its `__FIELD_MASK`. The most useful mental model is “register field catalog for AMD display blocks,” where higher-level driver code supplies sequencing and semantics.
