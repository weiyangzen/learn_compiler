# Research: sources/bpf-next/drivers/gpu/drm/tegra/drm.h

Source group: `group-001809-14c2a05d1e7a`
Grouped report: `Docs/researches/groups/group-001809-14c2a05d1e7a_research.md`

## `sources/bpf-next/drivers/gpu/drm/tegra/drm.h`
Purpose: shared Tegra DRM internal header defining top-level driver state, client/context abstractions, output abstraction, cross-file helper prototypes, and exported subdriver symbols.

Important symbols/configuration:
- Core state: `tegra_drm`, including optional shared IOMMU domain, `drm_mm`, carveout `iova_domain`, client list, masks, pitch alignment, CRTC count, optional display hub.
- Submission abstractions: `tegra_drm_context`, `tegra_drm_client`, `tegra_drm_client_ops`.
- Output abstraction: `tegra_output` with bridge/panel/DDC/EDID/HPD, encoder, connector.
- Public helpers for output probing/init, AUX control, framebuffer helpers, DRM client registration.

Dependencies:
- Linux host1x/iova/gpio, DRM atomic/bridge/encoder/probe helper, Tegra UAPI, local GEM/hub/trace headers.

Integration role:
- Shared contract across `drm.c`, `dc.c`, `dpaux.c`, `dsi.c`, and other subdrivers not shown.
- `tegra_output` is the common encoder/connector wrapper used by DSI/HDMI/DP-style outputs.

Risks:
- Many pointers are optional and topology-dependent (`domain`, `hub`, `panel`, `bridge`, `shared_channel`); call sites must test them consistently.
- Internal helpers expose low-level memory/context behavior to multiple clients, so misuse can break IOMMU or submission state.

Study notes:
- `tegra_drm_client_ops` is the main extensibility seam for accelerator/display engines to plug into the generic submission framework.
- `tegra_output` intentionally merges DRM objects with Tegra-specific transport details.
