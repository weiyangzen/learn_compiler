# Research: sources/bpf-next/drivers/gpu/drm/bridge/sil-sii8620.h

Source group: `group-001618-4fdd5158356c`
Grouped report: `Docs/researches/groups/group-001618-4fdd5158356c_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/sil-sii8620.h`
- Purpose: Private hardware ABI header for `sil-sii8620.c`, defining the SiI8620 16-bit register map, bitfields, and value-construction macros used by the driver’s programming sequences.
- Important symbols/config: The file is organized by functional block: core/system registers (`REG_SYS_CTRL1`, `REG_DPD`), DDC/EDID registers, TMDS/RX/TPI registers, eMSC/MDT transport registers, CBUS/MSC/discovery registers, MHL datapath/PLL/CoC/DoC controls, and helper composition macros such as `VAL_TPI_FORMAT()`, `VAL_DISC_CTRL4()`, and `VAL_M3_CTRL_*`.
- Dependencies: Used directly by `sil-sii8620.c`; it also encodes wire-level MHL concepts through register fields that line up with `drm/bridge/mhl.h` constants and HDMI infoframe handling.
- Integration role: This header is the only place where the register-space segmentation and bit semantics are named. It is effectively the chip’s software-facing binary interface for the driver.
- Risks: The register namespace is huge and many fields are similar, so page/address confusion is easy. There is no type safety around register groups or field values; correctness depends on carefully pairing macros with the right page/range.
- Study notes: A practical reading order is by address range: `0x00xx` core/DDC, `0x02xx` TMDS/EDID/TPI, `0x03xx` eMSC and MHL datapath, `0x05xx` CBUS/MSC/discovery, `0x06xx` TPI/infoframes, `0x07xx` CoC/DoC. This makes the long initialization sequences in the `.c` file much easier to decode.
