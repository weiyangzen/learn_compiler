# Research: sources/bpf-next/drivers/staging/nvec/nvec_paz00.c

Source group: `group-003342-c9f9c30c70ee`
Grouped report: `Docs/researches/groups/group-003342-c9f9c30c70ee_research.md`

## `sources/bpf-next/drivers/staging/nvec/nvec_paz00.c`
- Purpose: small OEM-specific NVEC child exposing PAZ00 side LEDs through the LED class.
- Key symbols: `NVEC_LED_REQ`, `struct nvec_led`, `nvec_led_brightness_set()`, `nvec_paz00_probe()`.
- Dependencies/integration: uses LED subsystem `led_classdev` plus `nvec_write_async()` to send an OEM command (`0x0d 0x10 0x45 0x10 <value>`).
- Risks: no explicit remove callback; relies on devm-managed lifetime. Brightness values are passed directly into firmware with `NVEC_LED_MAX` 8, so hardware expectations are implicit.
- Study notes: state is simple enough that userspace-visible brightness is manually mirrored in `cdev.brightness`.
