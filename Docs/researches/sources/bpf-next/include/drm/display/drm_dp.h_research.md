# Research: sources/bpf-next/include/drm/display/drm_dp.h

Source group: `group-003715-d7326e44f6c5`
Grouped report: `Docs/researches/groups/group-003715-d7326e44f6c5_research.md`

## `sources/bpf-next/include/drm/display/drm_dp.h`
- Purpose: canonical DisplayPort/DPCD protocol definition header. It provides register addresses, bit definitions, packet structs, protocol enums, and constant sizes used across the DRM DP stack.
- Important symbols: massive DPCD map (`DP_*` addresses/macros), AUX protocol opcodes/replies, training and status bits, DSC/FEC/PSR/Panel Replay/PCON/HDCP/tunneling/LTTPR definitions, sideband message constants, SDP packet structs (`dp_sdp_header`, `dp_sdp`), and semantic enums for pixel format, colorimetry, dynamic range, content type, and adaptive-sync operation mode.
- Dependencies/integration: foundational include for DP helpers, AUX transport, MST, DSC, HDCP, tunnel, and sink/branch capability parsing. Most later headers in this manifest build directly on its macros and struct layout.
- Risks: this file defines protocol ABI. Numeric correctness matters more than code style. There is duplicate `#define DP_TEST_MISC0 0x232`, which is benign only because the value matches; this kind of repetition is a maintenance hazard. Many helpers elsewhere depend on array indexing relative to base offsets defined here.
- Study notes: read in layers: AUX basics, receiver caps, link config/status, downstream/branch/PCON/HDCP extensions, then payload structs/enums. The offset arithmetic macros for LTTPR/FEC regions are especially important for advanced link training paths.
