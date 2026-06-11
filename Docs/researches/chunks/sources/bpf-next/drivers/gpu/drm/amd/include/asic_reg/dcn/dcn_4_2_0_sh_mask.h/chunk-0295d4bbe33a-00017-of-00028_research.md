## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`

This chunk is a generated-style AMD DCN 4.2.0 ASIC register bitfield header. It defines `#define` constants for register field shifts and masks, used by driver code to compose, extract, and update memory-mapped display hardware registers.

Important visible symbol families:

- `DP0_*` / `DP1_*`: DisplayPort link, PHY, stream, secondary-data-packet, MST/MSO, ALPM, FEC, CRC, timing, MSA/VBID, symbol-count, and fast-training fields.
- `DIG1_*` / `DIG2_*`: Digital encoder front-end/back-end, HDMI/TMDS packet/control/status, CRC, FIFO, clocking, reset, metadata, and generic packet fields.
- `VPG1_*` / `VPG2_*`: Video packet generator generic packet access/data, frame/immediate update control, status, ISRC, and memory power fields.
- `APG1_*` / `APG2_*`: Audio packet generator reset/enable, DP audio stream ID, debug audio generation, ACP/audio-info packets, IEC 60958 channel status fields, audio CRC, ramp controls, DTO controls, status, and memory power.
- `DME1_*` / `DME2_*`: Metadata engine enable, stream type, HUBP requestor selection, double-buffer status/clear/disable, missed transmission status, and memory power.

The naming convention is consistent:  
`REGISTER__FIELD__SHIFT` gives the bit offset, while `REGISTER__FIELD_MASK` gives the packed field mask. Most masks are 32-bit register masks with `L` suffixes. Multi-instance blocks duplicate the same field layout with numeric prefixes, for example `DP1_`, `DIG1_`, `VPG1_`, then `VPG2_`, `APG2_`, `DME2_`, `DIG2_`.

Dependencies are implicit preprocessor consumers only: this header has no functions, types, includes, or executable logic in the visible chunk. It is intended to be consumed by AMD DRM display register access helpers that know the corresponding register addresses from companion offset/address headers.

Integration role: this file is ABI/hardware-interface relevant. The constants encode the bit-level contract between kernel driver code and DCN 4.2.0 display hardware. Incorrect values would affect link training, HDMI/DP packet transmission, audio metadata, power management, CRC diagnostics, and display stream enable/disable sequencing.

Risks and gotchas:

- The chunk begins mid-definition (`RIOD__SHIFT 0x14`), so this is not a complete file view.
- Several fields have side-effect semantics suggested by names like `*_ACK`, `*_CLEAR`, `*_CLR`, `*_RESET`, `*_PENDING`, and `*_STATUS`; consumers must respect hardware write/read behavior.
- Repeated instance blocks look mechanically generated; hand edits risk breaking only one instance while leaving siblings inconsistent.
- Wide masks such as `0xFFFFFFFFL`, high-bit masks like `0x80000000L`, and packed multi-field masks require unsigned-aware usage in C expressions.
- Typo-like names such as `CONFLICT_OCCURED` appear in macro names and must be preserved exactly for compatibility.

Study notes: read this together with the matching address/offset header and the AMD display register helper macros. The useful learning target is not individual macro memorization, but recognizing the register block structure: VPG/APG/DME/DIG blocks feed packet/audio/metadata/encoder behavior, while DP blocks control link framing, PHY state, stream timing, SDP/GSP packets, MST/MSO allocation, and low-power link transitions.
