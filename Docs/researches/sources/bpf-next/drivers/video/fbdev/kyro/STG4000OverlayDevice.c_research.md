# Research: sources/bpf-next/drivers/video/fbdev/kyro/STG4000OverlayDevice.c

Source group: `group-003486-96ba64e16169`
Grouped report: `Docs/researches/groups/group-003486-96ba64e16169_research.md`

## `sources/bpf-next/drivers/video/fbdev/kyro/STG4000OverlayDevice.c`
- Purpose: STG4000 overlay engine programming, including surface creation, blending mode, scaling/decimation, and viewport setup.
- Important symbols: global overlay state `ovlWidth/ovlHeight/ovlStride/ovlLinear`; `ResetOverlayRegisters()`, `CreateOverlaySurface()`, `SetOverlayBlendMode()`, `EnableOverlayPlane()`, `SetOverlayViewPort()`; `adwDecim8[]` is the vertical decimation pattern table.
- Dependencies: raw STG register macros and overlay enums from `STG4000Reg.h`.
- Integration role: used by Kyro fb ioctl paths to create a single overlay surface and place/scale it on screen.
- Risks/study notes: file-scope globals make this non-reentrant and effectively single-device. `SetOverlayViewPort()` is dense integer math with clipping/decimation interactions; it is the main place to inspect overlay placement bugs. In `CreateOverlaySurface()`, the planar UV width expression for odd widths is suspicious due to operator precedence and may fail to round up correctly.
