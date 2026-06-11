# Research: sources/bpf-next/include/dt-bindings/pinctrl/apple.h

Source group: `group-003733-d4710d24bb45`
Grouped report: `Docs/researches/groups/group-003733-d4710d24bb45_research.md`

## `sources/bpf-next/include/dt-bindings/pinctrl/apple.h`
Purpose: compact Apple pinmux encoding helpers. Important symbols: `APPLE_PINMUX(pin, func)`, `APPLE_PIN(pinmux)`, and `APPLE_FUNC(pinmux)`. Dependencies/integration: used by Apple pinctrl bindings to pack and unpack pin/function pairs. Risks/study notes: very small API surface; function occupies the high 16 bits, so callers should not exceed that field width.
