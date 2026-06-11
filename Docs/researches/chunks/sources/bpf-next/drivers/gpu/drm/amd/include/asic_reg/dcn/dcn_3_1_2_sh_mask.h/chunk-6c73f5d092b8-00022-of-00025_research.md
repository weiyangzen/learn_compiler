## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`

Partial view of a generated AMD DCN 3.1.2 register shift/mask header. This chunk contains only preprocessor constants: `*_SHIFT` bit positions and `*_MASK` bit masks for display, DisplayPort, VGA, Azalia/HD-audio, and stream/endpoint register fields. It has no functions, structs, includes, or executable logic in the visible region.

Important symbol groups visible:

- `DP_SYM32_ENC3_*`: DisplayPort symbol encoder 3 sideband packet controls, audio SDP controls, metadata packet controls, MSA/VBID/video stream controls, panel replay, video CRC, memory power, and spare register masks.
- `DP_LINK_ENC0_*` / `DP_LINK_ENC1_*`: HPO DP link encoder clock control and spare fields.
- `DP_DPHY_SYM320_*` / `DP_DPHY_SYM321_*`: DP DPHY symbol32 control/status, VC rate, SAT virtual channel allocation/status, test pattern config, PRBS seeds, custom test pattern data, error status, symbol override, and CRC config/status/count fields.
- `DCHVM_*`: display host VM init, clock gating, memory power request/status, and RIOMMU prefetch/status fields.
- `SEQ*`, `CRT*`, `GRA*`, `ATTR*`: legacy VGA sequencer, CRT controller, graphics controller, and attribute-controller indexed register field definitions.
- `AZALIA_F2_*`, `AZF0STREAM*`, `AZF0ENDPOINT0_*`: HDMI/DP audio codec converter, pin, root, descriptor, sink-info, CRC, stream latency/FIFO, and endpoint register fields.

Dependencies are implicit: these macros are meant to be consumed by AMD DRM/DC register access helpers elsewhere, likely paired with address-definition headers and macros that compose register writes from field masks/shifts. The file itself depends only on the C preprocessor. The naming convention encodes register block, register name, field name, and whether the constant is a shift or mask.

Integration role is hardware ABI/binary-tooling relevant: these constants define exact bit layouts for MMIO or indexed hardware registers. Driver code can use them to pack/unpack register values without hard-coded literals. The repeated instance suffixes, such as `SYM320`/`SYM321`, `LINK_ENC0`/`LINK_ENC1`, and `AZF0STREAM0` through `AZF0STREAM15`, indicate replicated hardware blocks with identical field layouts but instance-specific macro names.

Risks:

- This chunk begins mid-definition (`CE_MASK 0x00000080L`), so the preceding macro name/context is unavailable.
- Masks and shifts are hardware-contract values; incorrect edits can silently break display/audio bring-up, link training, CRC diagnostics, power management, or legacy VGA behavior.
- Many repeated blocks are mechanically generated. Manual changes risk inconsistent instance definitions, especially across `DP_DPHY_SYM320` vs `DP_DPHY_SYM321` and `AZF0STREAM0` through `AZF0STREAM15`.
- Some fields use full-width masks like `0xFFFFFFFFL`; consumers must avoid shifting or sign-sensitive operations that assume narrower fields.
- Several fields describe status or pending bits, for example `*_PENDING`, `*_STATUS`, `CRC_DONE`, and error masks. Write semantics are not visible here, so this header alone is insufficient to know whether fields are read-only, write-one-clear, latched, or double-buffered.

Study notes:

- Treat this as generated register metadata, not handwritten logic.
- Read macro names structurally: `REGISTER__FIELD__SHIFT` gives the bit offset, and `REGISTER__FIELD_MASK` gives the already-positioned mask.
- The DP sections cover both packet/video stream controls and lower-level PHY scheduling/test/CRC fields.
- The Azalia sections model both output and input codec paths, including stream format, channel IDs, digital converter status, pin sense/configuration, multichannel enables, LPIB snapshots, and audio descriptor/sink metadata.
- To understand behavior, pair this file with the corresponding register address header and the driver code that invokes these macros; this chunk alone only defines bit layout.
