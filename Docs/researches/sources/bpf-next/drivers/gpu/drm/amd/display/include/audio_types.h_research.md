# Research: sources/bpf-next/drivers/gpu/drm/amd/display/include/audio_types.h

Source group: `group-001449-0f7a1e675dc7`
Grouped report: `Docs/researches/groups/group-001449-0f7a1e675dc7_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/include/audio_types.h`
- Purpose: display-audio data model header for DP/HDMI audio programming and DTO calculations.
- Important symbols/configuration: defines DP link info, CRTC timing info, Azalia clock info, PLL/source enums, channel-association bitfields, and the composite `audio_output` structure tying engine, signal, timing, link, and PLL together.
- Dependencies/integration/risk/study notes: depends on signal, fixed-point, and DP type headers; it is a pure type/schema file, not logic. Risk is ABI/layout sensitivity of bitfields and unit conventions (`100Hz`, `10kHz`, `kbps`, `kHz`) that callers must honor precisely.
