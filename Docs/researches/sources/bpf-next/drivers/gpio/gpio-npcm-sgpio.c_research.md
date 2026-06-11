# Research: sources/bpf-next/drivers/gpio/gpio-npcm-sgpio.c

Source group: `group-001312-c67fec4ede56`
Grouped report: `Docs/researches/groups/group-001312-c67fec4ede56_research.md`

## `sources/bpf-next/drivers/gpio/gpio-npcm-sgpio.c`
Nuvoton NPCM serial-GPIO driver for parts with separate output and input line ranges, per-bank read/write/event registers, and SoC-specific shift-clock dividers supplied through OF match data (`npcm750_sgpio_pdata`, `npcm845_sgpio_pdata`). Important pieces are `struct npcm_sgpio`, the static `npcm_sgpio_banks[]` register map, `npcm_sgpio_init_port()` for programming input/output port counts from `nuvoton,input-ngpios` and `nuvoton,output-ngpios`, and a chained IRQ path that only marks the input half of the line space as IRQ-capable. It integrates as a plain MMIO gpiochip with a parent IRQ, but study the offset split carefully: outputs occupy `[0, nout)`, inputs follow immediately after, and several behaviors are easy to trip over, including `direction_output()` effectively delegating to `set()` with no range rejection and `npcm_sgpio_set_type()` OR-ing new event bits without clearing previous mode bits first.
