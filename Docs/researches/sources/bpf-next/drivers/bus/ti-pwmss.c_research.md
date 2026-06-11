# Research: sources/bpf-next/drivers/bus/ti-pwmss.c

Source group: `group-001079-cd48924e997c`
Grouped report: `Docs/researches/groups/group-001079-cd48924e997c_research.md`

## `sources/bpf-next/drivers/bus/ti-pwmss.c`
- Purpose: minimal TI PWM Subsystem bus node driver. It enables runtime PM on the parent and populates child devices under the PWMSS node.
- Important symbols: `pwmss_probe()`, `pwmss_remove()`, and the single compatible `"ti,am33xx-pwmss"`.
- Dependencies/integration: platform driver with runtime PM and OF child population only; no MMIO, clocks, or resets handled here.
- Risks/study notes: if child population fails the driver logs `"no child node found"` even though the error could be something else; remove does not depopulate children, so lifecycle management is intentionally delegated elsewhere.
