# Research: sources/bpf-next/drivers/gpio/gpio-logicvc.c

Source group: `group-001310-5583a275d0b7`
Grouped report: `Docs/researches/groups/group-001310-5583a275d0b7_research.md`

## `sources/bpf-next/drivers/gpio/gpio-logicvc.c`
- Purpose: small regmap-based GPIO driver exposing LogiCVC control bits as output GPIOs.
- Important symbols/configuration: offsets 0-4 map into `LOGICVC_CTRL_REG` starting at bit 11, offsets 5-8 map into `LOGICVC_POWER_CTRL_REG`; `logicvc_gpio_offset()` centralizes this translation; pins are effectively output-only.
- Dependencies/integration: OF platform driver (`xylon,logicvc-3.02.a-gpio`); prefers parent syscon regmap, otherwise creates a private MMIO regmap from its own resource.
- Risks/study notes: driver has no input-direction implementation and `direction_output()` simply writes value; total GPIO count is fixed to 9 from two discontiguous register fields; fallback private regmap max register depends on resource size.
