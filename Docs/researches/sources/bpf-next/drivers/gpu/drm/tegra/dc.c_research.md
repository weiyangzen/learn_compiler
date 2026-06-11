# Research: sources/bpf-next/drivers/gpu/drm/tegra/dc.c

Source group: `group-001809-14c2a05d1e7a`
Grouped report: `Docs/researches/groups/group-001809-14c2a05d1e7a_research.md`

## `sources/bpf-next/drivers/gpu/drm/tegra/dc.c`
Purpose: main Tegra display-controller/CRTC implementation for legacy DC and newer `nvdisplay` heads. It owns plane setup, atomic CRTC hooks, IRQ/stat handling, clocks/OPP, runtime PM, DT matching, and host1x client lifecycle.

Important symbols/configuration:
- Window programming path: `tegra_dc_setup_window()`, `compute_dda_inc()`, `compute_initial_dda()`, `tegra_plane_setup_blending[_legacy]()`.
- Plane validation/update: `tegra_plane_atomic_check()`, `tegra_plane_atomic_update()`, cursor-specific `tegra_cursor_atomic_*()`.
- CRTC flow: `tegra_crtc_atomic_enable()/disable()/begin()/flush()/check()`, `tegra_crtc_atomic_post_commit()`.
- Bandwidth/ICC logic: `tegra_crtc_calculate_memory_bandwidth()`, `tegra_crtc_update_memory_bandwidth()`.
- SoC tables: `tegra*_dc_soc_info`, window-group tables for Tegra186/194, `tegra_dc_of_match`.
- Debug/observability: debugfs `regs`, `crc`, `stats`; IRQ stats in `tegra_dc_irq()`.

Dependencies:
- Linux clock/reset/PM/OPP/interconnect/OF/platform APIs.
- DRM atomic, plane, CRTC, vblank, framebuffer helpers.
- Local Tegra DRM pieces from `dc.h`, `drm.h`, `gem.h`, `hub.h`, `plane.h`, plus RGB output hooks (`tegra_dc_rgb_*`).
- Host1x syncpoints and client suspend/resume.

Integration role:
- Creates primary/overlay/cursor planes and binds them to a DRM CRTC.
- Bridges encoder clock requirements via `tegra_dc_state_setup_clock()`, consumed by outputs like DSI.
- Cooperates with host1x and IOMMU attach/detach during init/exit.
- For nvdisplay, shared planes come from window groups rather than fixed legacy windows.

Risks:
- Hardware programming is heavily SoC-conditional; wrong `soc_info` flags alter blending, filtering, tiling, cursor, or interrupt behavior.
- Bandwidth accounting is subtle; overlap math assumes legacy max-3-plane topology and explicitly skips nvdisplay.
- Cursor async update path depends on exact state invariants and manual ACT/UPDATE writes.
- Several comments note hardware quirks/workarounds (`coupled_pm`, RGB power bits, block-linear filtering, vblank syncpoint limitations).

Study notes:
- Read as three layers: plane programming, CRTC atomic sequencing, then probe/runtime/SoC tables.
- `tegra_dc_window` is the staging struct translating DRM plane state into register writes.
- Legacy DC and nvdisplay share the file but diverge in shared planes, interrupts, cursor clipping, and register semantics.
