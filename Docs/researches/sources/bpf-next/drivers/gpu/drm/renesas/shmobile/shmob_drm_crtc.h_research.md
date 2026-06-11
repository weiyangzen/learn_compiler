# Research: sources/bpf-next/drivers/gpu/drm/renesas/shmobile/shmob_drm_crtc.h

Source group: `group-001800-c9240ccf264a`
Grouped report: `Docs/researches/groups/group-001800-c9240ccf264a_research.md`

## `sources/bpf-next/drivers/gpu/drm/renesas/shmobile/shmob_drm_crtc.h`
- Purpose: declares SH Mobile CRTC and legacy connector wrapper types plus creation helpers.
- Important symbols: `struct shmob_drm_crtc` stores the pending vblank event and waitqueue; `struct shmob_drm_connector` wraps a connector with its encoder and fixed `videomode`.
- Dependencies/configuration: shared between the driver, KMS, and plane code.
- Integration role: exposes the minimal private state needed by IRQ and modeset logic.
- Risks: connector wrapper exists only for the legacy pdata path, so readers must not assume it is always present.
- Study notes: the private CRTC state is deliberately tiny because most hardware state is kept in the parent device.
