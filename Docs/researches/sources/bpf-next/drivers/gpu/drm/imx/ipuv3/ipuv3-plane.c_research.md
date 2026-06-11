# Research: sources/bpf-next/drivers/gpu/drm/imx/ipuv3/ipuv3-plane.c

Source group: `group-001701-6c05552eb00f`
Grouped report: `Docs/researches/groups/group-001701-6c05552eb00f_research.md`

## `sources/bpf-next/drivers/gpu/drm/imx/ipuv3/ipuv3-plane.c`
- Purpose: IPUv3 plane implementation, covering address math for many pixel formats, PRG/PRE usage, IDMAC/DMFC/DP programming, deferred disable, and PRE assignment policy.
- Important symbols/config: `struct ipu_plane_state { use_pre; }`; supported format arrays; `ipu_plane_atomic_check()` enforces alignment/stride/multiplanar constraints and may force `crtc_state->mode_changed`; `ipu_planes_assign_pre()` allocates scarce PRE channels.
- Dependencies: DRM atomic/framebuffer DMA helpers and broad IPUv3 block APIs (`idmac`, `cpmem`, `dmfc`, `dp`, `prg`).
- Integration role: translates DRM plane state into IPU DMA descriptors/channels; also informs master atomic policy through PRE assignment and forced modesets.
- Risks: format-specific buffer-offset rules are strict and hardware-driven; many updates intentionally escalate to full modesets; PRE assignment is global-per-atomic-state and can fail tiled scans if resources are exhausted.
- Study note: distinguish the two fast paths in `ipu_plane_atomic_update()`: pure buffer flip when no modeset is needed, versus full channel reprovisioning.
