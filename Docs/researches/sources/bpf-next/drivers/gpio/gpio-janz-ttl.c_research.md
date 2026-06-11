# Research: sources/bpf-next/drivers/gpio/gpio-janz-ttl.c

Source group: `group-001310-5583a275d0b7`
Grouped report: `Docs/researches/groups/group-001310-5583a275d0b7_research.md`

## `sources/bpf-next/drivers/gpio/gpio-janz-ttl.c`
- Purpose: GPIO output driver for Janz MODULbus VMOD-TTL module, modeling three latched output ports as 20 GPIOs.
- Important symbols/configuration: `ttl_setup_device()` resets hardware, configures open-drain mode, forces all ports to outputs, zeros them, then enables ports; shadow bytes (`porta_shadow`, etc.) are authoritative for reads; all set operations write big-endian 16-bit port registers.
- Dependencies/integration: simple platform driver named `janz-ttl`; depends on Janz platform data existing but does not actually consume fields beyond presence check; uses one MMIO resource.
- Risks/study notes: no input or direction-change support despite the generic GPIO interface; `get` returns software shadow rather than hardware state; initialization has immediate electrical effects by driving all outputs low.
