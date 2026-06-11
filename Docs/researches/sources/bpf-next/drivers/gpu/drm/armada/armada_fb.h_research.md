# Research: sources/bpf-next/drivers/gpu/drm/armada/armada_fb.h

Source group: `group-001611-7827dee3f1a2`
Grouped report: `Docs/researches/groups/group-001611-7827dee3f1a2_research.md`

## `sources/bpf-next/drivers/gpu/drm/armada/armada_fb.h`
Small framebuffer header declaring `struct armada_framebuffer` and helpers to create or cast framebuffer objects. The extra `fmt` and `mod` fields carry Armada-specific scanout encoding derived in `armada_fb.c`. Study note: this is the point where generic DRM framebuffer metadata starts carrying hardware-facing scanout state.
