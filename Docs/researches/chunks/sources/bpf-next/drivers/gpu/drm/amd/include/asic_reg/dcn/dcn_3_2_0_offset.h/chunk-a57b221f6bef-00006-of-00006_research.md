## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h`

Partial view of a generated AMD DCN 3.2.0 ASIC register-offset header. This chunk defines C preprocessor constants mapping display, DisplayPort, HDA/Azalia audio, VGA legacy, and PHY indirect registers to numeric offsets/indexes. It ends the header with `#endif`, so this is the tail of the file.

Important symbol groups:

- `regVPG9_*`: Video Packet Generator 9 registers for generic packet access/data, GSP update control, status, memory power, ISRC, and MPEG info.
- `regDP_SYM32_ENC3_*`: HPO DisplayPort 32-symbol encoder 3 controls, including video FIFO, MSA fields, SDP/GSP controls, audio SDP controls, metadata packet control, stream/VBID/panel replay, CRC, memory power, and spare register.
- `regDP_LINK_ENC0_*`, `regDP_LINK_ENC1_*`: HPO DP link encoder clock/spare registers.
- `regDP_DPHY_SYM320_*`, `regDP_DPHY_SYM321_*`: DP DPHY symbol32 control/status, VC rate controls, SAT VC registers, training pattern/custom pattern registers, error status, symbol override, and CRC controls.
- `regRDPCSPIPE[0-4]_RDPCSPIPE_PHY_CNTL6`: DPCS pipe PHY control register aliases for five pipes.
- `regCORB_*`, `regRIRB_*`, `regAZSTREAM[0-7]_*`: HDA/Azalia controller and output stream descriptor offsets, including DMA buffer descriptors, format, FIFO, LPIB aliases, and command/response interfaces.
- `ixSEQ*`, `ixCRT*`, `ixGRA*`, `ixATTR*`: VGA indexed register constants.
- `ixAZALIA_F2_*`, `ixAZF0*`: Azalia codec/root/endpoint/input-endpoint/stream indirect register constants for converter controls, pin controls, audio descriptors, sink info, CRC channels, multichannel controls, LPIB snapshots, HBR, hot plug, status, and interrupts.
- `ixC20_PHY_CR[0-4]_*`: C20 PHY CR indirect offsets for lane VGA status and TX/RX IRQ mask registers.

Configuration pattern:

- Direct MMIO-style register macros use `reg...` names with a paired `..._BASE_IDX`.
- In this chunk, most DCN/display blocks use `_BASE_IDX 2`; HDA controller/stream registers use `_BASE_IDX 0`, while alias registers such as `regWALL_CLOCK_COUNTER_ALIAS` and stream LPIB aliases use `_BASE_IDX 1`.
- Indirect/indexed registers use `ix...` names and do not have visible `_BASE_IDX` companions in this chunk.
- Address-block comments provide hardware block names and base addresses, but the actual macros store final register offsets such as `0x38d9`, `0x36c0`, or indexed values such as `0x2706`.

Dependencies and integration role:

- This header is consumed by AMDGPU/DCN display code as a compile-time register map. Driver implementation files can refer to symbolic register names instead of hard-coded offsets.
- It likely pairs with separate mask/shift headers or register-access helper macros, but only offsets are visible here.
- ABI relevance is hardware-facing rather than userspace ABI: changing these values changes which MMIO or indexed hardware registers the driver touches.

Risks:

- These constants are extremely sensitive to generation accuracy. A single wrong offset or `_BASE_IDX` can redirect reads/writes to unrelated hardware registers.
- Many repeated endpoint/input-endpoint blocks have identical local offsets distinguished only by macro prefixes; copy/paste or generator errors would be hard to spot by review.
- Several names intentionally alias the same numeric offset, such as HDA control/status/size fields sharing `0x0001` or stream FIFO/format sharing one offset. Consumers must rely on bit fields elsewhere, not uniqueness of offsets.
- Partial chunk begins mid-context (`dec` and preceding definitions are not visible), so file-level include guards, licensing, and earlier register families cannot be assessed from this excerpt.

Study notes:

- Read macro prefixes as hardware topology: `DP_SYM32_ENC3` is one encoder instance, `DP_DPHY_SYM320/321` are DPHY instances, `AZSTREAM0-7` are stream descriptors, and `AZF0ENDPOINT0-7` are repeated codec endpoint banks.
- For register-access code, always carry both the register macro and its `_BASE_IDX` where the local accessor expects a base index.
- Treat `ix*` constants as indexed/indirect register addresses, distinct from `reg*` direct register offsets.
- The repeated Azalia endpoint sections are useful for recognizing generator structure: endpoint 0 through 7 expose the same converter, pin, descriptor, sink-info, hot-plug, LPIB, and audio-status register layout.
