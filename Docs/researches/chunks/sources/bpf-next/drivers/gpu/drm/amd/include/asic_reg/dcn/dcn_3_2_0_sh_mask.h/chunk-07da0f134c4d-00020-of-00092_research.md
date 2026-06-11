## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

Partial generated AMD DCN 3.2 register bitfield header. This chunk defines `#define` constants for register field shifts and masks, not executable logic. The visible content covers DisplayPort HPO/SYM32 encoders, DP DPHY blocks, DPCS/RDPCS PHY controls, HDA/Azalia controller and stream descriptors, legacy VGA indexed registers, codec pin/converter controls, audio descriptors, sink info, and CRC result registers.

Important symbol families:

- `DP_SYM32_ENC3_*`: DisplayPort Symbol32 encoder 3 control fields for GSP sideband packets, SDP/audio metadata, video MSA/VBID/stream/CRC, memory power, and spare registers. Repeated `GSP_CONTROL8` through `GSP_CONTROL14` share identical field layouts: enable bits, one-shot trigger, double buffering, payload size, SOF reference, pending/deadline status, and 16-bit line number.
- `DP_LINK_ENC0_*`, `DP_LINK_ENC1_*`: HPO DP link encoder clock enable/status masks.
- `DP_DPHY_SYM320_*`, `DP_DPHY_SYM321_*`: two similar DP DPHY Symbol32 instances. Define DPHY enable/reset, mode/lane count, VC rate counters, SAT slot assignment/status, test pattern configuration/seeds/custom symbols, error status, symbol override, and CRC configuration/status/count fields.
- `RDPCSPIPE[0-4]_RDPCSPIPE_PHY_CNTL6_*`: repeated PHY DP alternate-mode fields: `DPALT_DP4`, `DPALT_DISABLE`, and disable acknowledgement.
- HDA controller fields: `CORB_*`, `RIRB_*`, immediate command/response interfaces, DMA position buffer base addresses, and wall clock alias.
- `AZSTREAM[0-7]_OUTPUT_STREAM_DESCRIPTOR_*`: repeated output stream descriptor controls for reset/run/interrupt/error/FIFO status, link position, cyclic buffer length, last valid index, FIFO size, format, BDL base address, and aliases.
- Legacy VGA indexed fields: `SEQxx`, `CRTxx`, `GRAxx`, and `ATTRxx` define classic VGA sequencer, CRTC, graphics, and attribute controller bit layouts.
- `AZALIA_F2_CODEC_*`: HDMI/DP audio codec converter and pin-control fields, including stream format, channel/stream ID, digital converter status, speaker/channel allocation, audio descriptors, multichannel enable/mute/channel IDs, IEC 60958 channel-status override bytes, sink info, pin sense, and widget capabilities.
- `AZALIA_INPUT_CRC*` / `AZALIA_CRC*`: per-channel CRC result masks for 8 channels.

Dependencies are implicit: these macros are intended to be included by AMDGPU/DC display code that performs MMIO register reads/writes through generated register access helpers. The `_SHIFT` and `_MASK` naming convention enables field composition/extraction without hard-coded numeric literals in driver logic.

Integration role: this file is hardware ABI documentation encoded as C preprocessor constants. Correctness matters because register writes must match the DCN 3.2.0 hardware layout exactly. The repeated instance prefixes distinguish otherwise identical register layouts across encoder, DPHY, stream, pipe, and codec instances.

Risks:

- This chunk starts mid-definition, so the first visible line appears truncated and cannot be validated in isolation.
- Many repeated blocks are mechanically generated; copy/paste or generator errors would be hard to spot manually but could affect only one hardware instance.
- Masks use `L` suffixes and include full-width values like `0xFFFFFFFFL`; consumers must use compatible integer widths to avoid sign/width surprises on unusual build targets.
- Fields marked as status, pending, reset, or ack likely have hardware side effects or timing constraints, but this header does not encode access semantics.
- Audio/DP/VGA domains are colocated in one large header, so accidental use of the wrong instance-prefixed macro is a practical maintenance risk.

Study notes: read this file as a register map, not as driver behavior. For any field, pair the `_SHIFT` and `_MASK` definitions with the matching address definition from the companion DCN 3.2.0 register header. The most useful patterns in this chunk are the repeated layouts: `AZSTREAM0-7`, `DP_DPHY_SYM320/321`, `RDPCSPIPE0-4`, and audio descriptor arrays all indicate per-instance hardware blocks with identical field schemas.
