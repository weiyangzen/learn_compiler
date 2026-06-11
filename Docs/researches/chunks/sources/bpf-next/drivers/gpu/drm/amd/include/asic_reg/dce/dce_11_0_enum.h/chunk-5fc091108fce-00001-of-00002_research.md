## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_0_enum.h` (partial chunk)

Purpose: this header is a hardware-description table for AMD DCE 11.0 display/IO registers. It defines hundreds of `typedef enum` types whose constants encode legal bitfield values for register programming; there is no executable logic here.

Important symbols/configuration: the file uses a strict `FIELDNAME_VARIANT = literal` pattern and an include guard `DCE_11_0_ENUM_H`. Visible enum families cluster by display block prefix, which is the main way to study it:
- `CRTC_*`: scanout/timing/interrupt/trigger/update-lock/test-pattern control.
- `DCP_*`, `FMT_*`, `LB*`, `SCL_*`, `BLND_*`, `COL_MAN_*`, `UNP_*`: graphics surface format, LUT/gamma/CSC, line-buffer, scaler, blender, color-management, and unpack/rotation state.
- `DCIO_*`, `TMDS_*`, `DIG_*`, `HDMI_*`, `DP_*`, `DPHY_*`: external interface muxing, TMDS/HDMI/DisplayPort transport, AUX, PHY, training, CRC/test modes.
- `AFMT_*`, `AZALIA_*`, `OUTPUT_STREAM_DESCRIPTOR_*`: HD-audio/Azalia codec and stream formatting/control.
- `DebugBlockId`: hardware debug block selector IDs, likely for internal trace/debug muxes.

Dependencies: the header is standalone in this chunk and has no includes. Its real dependency is on register-definition code elsewhere that packs these numeric values into MMIO bitfields. These enums are effectively part of the driver-to-hardware ABI: the integers must exactly match silicon documentation.

Integration role: consumers include this header to avoid magic numbers when programming ASIC registers. The naming ties each enum to a specific register field, so call sites can write symbolic values while preserving exact encodings. Because many values are `0x0/0x1` booleans or small mux selectors, this file is likely shared across low-level register write helpers and mode-setting/display pipeline code.

Risks:
- Reserved encodings appear frequently; using them accidentally can produce undefined hardware behavior.
- There are visible spelling/legacy oddities (`PROGRASSIVE`, `MASIK`, duplicated “reserved” forms, long awkward names), so this looks generated/document-derived rather than hand-curated; do not normalize names casually because downstream code may depend on exact identifiers.
- Similar enums repeat across blocks with slightly different semantics; prefix discipline matters.
- Since this is a partial chunk, some enum families are cut off mid-definition, so do not assume completeness from this view alone.

Study notes: treat it as a lookup catalog, not logic. For reverse-engineering or patch review, first locate the block prefix (`CRTC`, `DCP`, `DP`, `AZALIA`, etc.), then map the exact register field name to its enum. The most meaningful content here is the hardware state space: mux sources, polarity bits, enable/disable flags, pixel formats/depths, interrupt ack/mask behavior, and transport/training modes.
