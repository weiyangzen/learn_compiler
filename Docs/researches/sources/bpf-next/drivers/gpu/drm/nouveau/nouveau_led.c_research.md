# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_led.c

Source group: `group-001735-97a72d979e54`
Grouped report: `Docs/researches/groups/group-001735-97a72d979e54_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_led.c`
Implements support for the NVIDIA logo LED through Linux LED class. It reads/writes PWM divider and duty registers (`0x61c880`, `0x61c884`) directly via NVIF MMIO and registers a `led_classdev` named `nvidia-logo` when a DCB GPIO entry indicates the feature exists.

Dependencies include LED class and NVKM GPIO discovery. Integration role is optional platform nicety initialized and suspended/resumed from the main DRM lifecycle.

Risks/study notes: direct register pokes are justified in comments but bypass a higher-level abstraction; any hardware routing changes would break assumptions. Brightness math uses a fixed 27 MHz input clock and 100 Hz PWM frequency.
