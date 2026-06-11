# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/gpio_global.h

Source group: `group-003323-80bebf2fdb21`
Grouped report: `Docs/researches/groups/group-003323-80bebf2fdb21_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/gpio_global.h`
Exports the CSS-visible GPIO policy constant `HIVE_GPIO_STROBE_TRIGGER_PIN` and reuses the block defs. It is a board/system integration hook; the only visible risk is hardcoding pin `2` without runtime negotiation.
