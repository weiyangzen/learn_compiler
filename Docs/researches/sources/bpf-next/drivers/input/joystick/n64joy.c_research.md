# Research: sources/bpf-next/drivers/input/joystick/n64joy.c

Source group: `group-002016-a400699b73d2`
Grouped report: `Docs/researches/groups/group-002016-a400699b73d2_research.md`

## `sources/bpf-next/drivers/input/joystick/n64joy.c`
- Purpose: platform driver for native N64 controllers using direct SI/PIF DMA interactions on N64 hardware.
- Important symbols/config: `PIF_RAM`/`SI_*` register constants; `struct joydata` overlays controller reply words with bitfields for buttons and signed stick axes; `n64joy_exec_pif()` performs outbound and inbound DMA sequences; `scandata` and `polldata` are fixed PIF command blocks.
- Dependencies/integration: requires MMIO resource for SI registers, cache maintenance helpers, and platform probing. Devices are discovered once at init and polled by a timer started on first open.
- Risks/study notes: no module exit/unload path by design; direct DMA/cache/register handling is architecture-specific and unforgiving; scan path assumes controllers are not hotpluggable and returns `-ENODEV` if none are found after printing the count.
