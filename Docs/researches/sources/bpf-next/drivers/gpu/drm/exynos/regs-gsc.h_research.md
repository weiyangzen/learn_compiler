# Research: sources/bpf-next/drivers/gpu/drm/exynos/regs-gsc.h

Source group: `group-001640-066a975c778d`
Grouped report: `Docs/researches/groups/group-001640-066a975c778d_research.md`

## `sources/bpf-next/drivers/gpu/drm/exynos/regs-gsc.h`
- Purpose: register definition header for the Exynos G-Scaler block.
- Important symbols: control/IRQ/config registers for input/output format, cropping, scaling ratios, buffer addresses, tiled modes, filter coefficient RAM, and bus/QoS settings; format bits distinguish RGB/YUV layouts, tiling, rotation, and local-vs-memory paths.
- Integration role: this defines the hardware contract for a GSC-based DRM/IPP driver to set crop/scale/rotate and DMA buffers.
- Risks/study notes: the header is broad and stateful, with separate input/output address banks and queueing semantics; many mode bits are interdependent, so misuse is easy without higher-level validation; sysreg writeback selection bits at the end show cross-block coupling.
