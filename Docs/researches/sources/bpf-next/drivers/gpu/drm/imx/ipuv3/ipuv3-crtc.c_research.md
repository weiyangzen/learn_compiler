# Research: sources/bpf-next/drivers/gpu/drm/imx/ipuv3/ipuv3-crtc.c

Source group: `group-001701-6c05552eb00f`
Grouped report: `Docs/researches/groups/group-001701-6c05552eb00f_research.md`

## `sources/bpf-next/drivers/gpu/drm/imx/ipuv3/ipuv3-crtc.c`
- Purpose: DRM CRTC implementation backed by IPUv3 DI/DC/PRG hardware.
- Important symbols/config: `struct ipu_crtc`; atomic enable/disable sequences around `ipu_prg`, `ipu_dc`, `ipu_di`; IRQ handler signals vblank and delays event delivery until plane updates are no longer pending.
- Dependencies: IPUv3 DC/DI/PRG/plane APIs, DRM atomic helpers, and `imx_crtc_state` metadata from encoders/bridges.
- Integration role: central modeset block for IPUv3, consuming adjusted modes and bus metadata to initialize DI sync and coordinating plane lifetimes with vblank/event flow.
- Risks: disable ordering matters to avoid hung IDMAC/DC state; `ipu_crtc_mode_set_nofb()` mutates timing for 8-pixel alignment; event delivery assumes plane pending-state accounting is correct.
- Study note: focus on `mode_set_nofb()` plus atomic enable/disable; that is where external encoder constraints become actual DI/DC programming.
