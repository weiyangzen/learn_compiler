# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_mode.h

Source group: `group-001326-8a67abdea769`
Grouped report: `Docs/researches/groups/group-001326-8a67abdea769_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_mode.h`
Large display/KMS type header defining CRTCs, connectors, encoders, audio pins, I2C buses, display callback tables, properties, and mode-management helpers. It also defines DRM-visible enums such as HPD IDs, vblank/pageflip IRQ slots, underscan/scaling options, and many per-plane/CRTC color-management properties.

Dependencies are DRM display headers, I2C, DP/MST, AMD display manager glue, and `amdgpu_irq.h`. Integration role is structural: this is the shared display-side object model used by KMS entry points and display backend code. Study notes: `AMDGPU_MAX_CRTCS/PLANES/HPD_PINS` are hard limits baked into many arrays; display color-property fields show how much of the user ABI is anchored in this private driver state.
