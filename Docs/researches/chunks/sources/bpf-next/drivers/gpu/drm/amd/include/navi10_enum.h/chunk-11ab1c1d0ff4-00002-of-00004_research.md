## `sources/bpf-next/drivers/gpu/drm/amd/include/navi10_enum.h`

This chunk is a large generated-style hardware enum header for AMD Navi10 DRM/GPU support. It defines register field values for many display, audio, graphics, memory, shader, and performance-counter blocks. The visible content is declaration-only: `typedef enum ...` constants and some `#define` numeric constants. There is no executable logic.

Important symbol groups visible:

- `DCIO_*` / `DCIOCHIP_*`: display I/O control values for external vsync muxing/masking, soft resets, DPHY lane select, DPCS interrupt controls, GPU timer read selects, impedance calibration, HPD, AUX/I2C pad modes, GPIO masking/driving, clock source selection, AUX/I2C analog tuning, and receiver selection.
- `AZ*`: Azalia/HDA controller, endpoint, stream, codec converter, pin control, DMA, CORB/RIRB, unsolicited response, stream format, mute, multichannel, HBR, widget capability, and memory power control enums.
- `DSCC`, `DSCCIF`, `DSC_TOP`: display stream compression configuration, versioning, line buffer depth, bits-per-component, enable flags, pixel format, memory power, and clock/test mux values.
- `CNV` / `WBSCL`: writeback/capture/scaler controls, stereo/interlaced/crop/capture modes, CRC controls, scaler coefficient RAM addressing, tap/phase/filter selection, overflow/host conflict interrupt handling, and outside-pixel strategy.
- `DPCSRX`, `DPCSTX`, `RDPCSTX`: DisplayPort PCS receiver/transmitter, DVI link mode, RDPCS resets, FIFO enables, clock gating, SRAM power state, PHY reference/rate/width/divider selections, DP-alt interrupt controls, and test clock muxing.
- `CB`: color buffer modes, blend factors/functions, CMASK codes, memory arbitration, source formats, and a very large `CBPerfSel` performance-event selector table.
- `TC` and `GL2`: texture/cache operation encodings, atomic op variants, NACK/fault reasons, and client IDs. These values appear ABI-like because opcode numeric values are explicitly assigned.
- `SPI`: shader processor interpolation/sample/fog/pnt-sprite formats, shader export formats, clock-gating modes, load-balancing wave selection, and a large `SPI_PERFCNT_SEL` selector list.
- `SQ`: texture sampler/resource format enums, shader wave types, SQ/SQC/SQG performance selector values, trap/thread-trace/debug command modes, exception bits, wait counter bit partitions, shader memory modes, EDC/FUE controls, and indirect register partition constants.
- `COMP`, `GE`, `GB`, `GLX`: compute data/control widths, geometry/VGT primitive/event/index/topology/stage controls, GE perf counters, draw command source/type values, EDC mode, and cache/perf selector enums.

Dependencies are minimal at this chunk level: it relies only on C enum and preprocessor syntax. It is likely consumed by other AMDGPU DRM register programming code that writes these numeric constants into MMIO/register fields, packet encoders, debug/perf tooling, or generated register access layers. The explicit assigned values are the core integration surface.

Risks and caveats:

- The chunk begins mid-declaration: `num DCIO_DIO_OTG_EXT_VSYNC_MUX {`, so the complete file context is unavailable and the first enum may be truncated from an original `typedef enum`.
- Many names contain apparent typos or generated spellings, such as `MASIK`, `STEAM`, `SLAVER`, `CAPABLILITY`, `PROCESING`, `DENROM`. These should not be “cleaned up” casually because downstream code may depend on exact symbol names.
- Several enums encode reserved or duplicate values. Treat reserved entries as hardware-defined encodings, not dead code.
- Numeric assignments are ABI/register-contract data. Reordering, renumbering, or deduplicating constants would be unsafe.
- Some generic names such as `ENABLE_ENUM`, `POWER_STATE_ENUM`, `BlendOp`, and `SourceFormat` are globally visible C identifiers and can collide if this header is included broadly.

Study notes: read this file as a hardware register dictionary, not an abstraction layer. The most useful way to understand a symbol is to search for its exact enum type or enumerator in register programming code and identify which register field consumes the value. For compiler or binary-tooling study, the `SQ`, `SPI`, `TC`, `GL2`, `CB`, and `GE/VGT_EVENT_TYPE` sections are especially relevant because they expose shader execution, cache operation, performance-counter, primitive, and event encodings.
