# Research: sources/bpf-next/include/drm/drm_fixed.h

Source group: `group-003717-480b1d7f2eb7`
Grouped report: `Docs/researches/groups/group-003717-480b1d7f2eb7_research.md`

## `sources/bpf-next/include/drm/drm_fixed.h`
Provides fixed-point math helpers used in DRM code: legacy `fixed20_12` helpers/macros, general 32.32 signed fixed-point constants and conversion/arithmetic helpers, and a small Q4 formatting helper family. It depends on kernel 64-bit math helpers and wordpart macros. Integration role is numeric utility for color/timing/scaling code that avoids floating point in kernel space. Risk points are overflow/precision behavior in multiply/divide/exp paths and the existence of multiple fixed-point formats in one header.
