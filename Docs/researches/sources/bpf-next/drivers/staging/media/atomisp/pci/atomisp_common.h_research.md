# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/atomisp_common.h

Source group: `group-003320-21a073e288d3`
Grouped report: `Docs/researches/groups/group-003320-21a073e288d3_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/atomisp_common.h`

Purpose: small shared definitions for AtomISP format/padding/common constants.

Important symbols/configuration:
- Global externs: `dbg_level`, `dbg_func`, `pad_w`, `pad_h`.
- Hardware/pipeline constants: `ISP2400_MIN_PAD_W`, `ISP2400_MIN_PAD_H`, `CSS_DTRACE_VERBOSITY_LEVEL`, `CSS_DTRACE_VERBOSITY_TIMEOUT`, `MRFLD_MAX_ZOOM_FACTOR`, `ATOMISP_CSS_ISP_PIPE_VERSION_2_7`.
- Format descriptors:
- `struct atomisp_format_bridge`: maps V4L2 pixel format to media bus code, CSS frame format, bit depth, description, and planar/non-planar handling.
- `struct atomisp_fmt`: flattened format descriptor with size/layout/bayer-order fields.

Dependencies:
- Depends on AtomISP public structs from `atomisp.h`, media-bus definitions, vb2 V4L2 types, compat layer, and CSS core header.

Integration role:
- Supplies the format metadata used by `atomisp_cmd.c` during `try_fmt`, padding calculation, bytesperline/sizeimage derivation, and sensor/ISP format conversion decisions.

Risks:
- `pad_w`/`pad_h` are global mutable state; correctness depends on how consistently they are maintained elsewhere.
- `atomisp_format_bridge` is central to format negotiation, so mismatches between `pixelformat`, `mbus_code`, `depth`, and `sh_fmt` can cascade into broken sensor setup or buffer sizing.

Study notes:
- `struct atomisp_format_bridge` is the key type to keep in mind when reading format-selection code.
- The minimum padding constants explain why `atomisp_get_padding()` in `atomisp_cmd.c` has hardware-specific adjustments.
