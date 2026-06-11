# Research: sources/bpf-next/arch/arm/mach-s3c/keypad.h

Source group: `group-000710-e1091b71e657`
Grouped report: `Docs/researches/groups/group-000710-e1091b71e657_research.md`

## `sources/bpf-next/arch/arm/mach-s3c/keypad.h`
- Purpose: board/platform keypad interface; exposes `samsung_keypad_set_platdata()` and arch GPIO hook `samsung_keypad_cfg_gpio()`, and imports `struct samsung_keypad_platdata`.
- Dependencies/integration: board code fills keypad matrix metadata here, while SoC code implements GPIO muxing. Risk: comments say platform data is copied, so call sites can use `__initdata`, but GPIO setup remains architecture-owned and must match row/col wiring.
