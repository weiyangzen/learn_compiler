# Research: sources/bpf-next/drivers/input/serio/ioc3kbd.c

Source group: `group-002030-a54bcca40d14`
Grouped report: `Docs/researches/groups/group-002030-a54bcca40d14_research.md`

## `sources/bpf-next/drivers/input/serio/ioc3kbd.c`
Purpose: SGI IOC3 PS/2 serio driver exposing separate keyboard and auxiliary ports from IOC3 registers.  
Important symbols/configuration: `ioc3kbd_data` bundles register block, two serio ports, existence flags, and shared IRQ; `ioc3kbd_wait()` polls write-pending bits; ISR reads `k_rd` and `m_rd` and forwards up to three bytes per register via `ioc3kbd_process_data()`.  
Dependencies/integration: platform driver using `devm_platform_ioremap_resource()`, `platform_get_irq()`, and serio core.  
Risks/study notes: IRQ is requested after registering the serio ports, so a failure path unregisters ports explicitly; existence flags are only toggled by serio start/stop, meaning hardware bytes are discarded until upper layers open the ports.
