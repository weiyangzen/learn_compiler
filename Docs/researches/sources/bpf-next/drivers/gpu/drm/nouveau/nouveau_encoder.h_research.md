# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_encoder.h

Source group: `group-001735-97a72d979e54`
Grouped report: `Docs/researches/groups/group-001735-97a72d979e54_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_encoder.h`
Defines encoder-side state used by Nouveau display code, especially DP and MST bookkeeping. `struct nouveau_encoder` embeds the DRM/I2C encoder, DCB output description, NVIF outp handle, connector link, mode state, audio state, and a large nested DP state block including DPCD, LTTPR caps, negotiated rates, link-training state, downstream port data, and `hpd_irq_lock`.

Dependencies include DRM DP/MST helpers, VBIOS DCB definitions, and older display pipeline headers. Integration role is to provide the shared encoder contract consumed by `nouveau_dp.c` and other display code; it also declares DP-related entrypoints and MST helpers.

Risks/study notes: the nested DP struct is stateful and cross-context, so the note on `hpd_irq_lock` is important. `caps.dp_interlace` is small but directly affects mode validation outcomes.
