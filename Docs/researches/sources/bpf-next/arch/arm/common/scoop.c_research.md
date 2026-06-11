# Research: sources/bpf-next/arch/arm/common/scoop.c

Source group: `group-000691-17593253fe06`
Grouped report: `Docs/researches/groups/group-000691-17593253fe06_research.md`

## `sources/bpf-next/arch/arm/common/scoop.c`
Purpose: Core support for Sharp SCOOP interface devices, mainly register reset/access, GPIO exposure, and simple suspend/resume state handling.

Important symbols/configuration: `struct scoop_dev`; exported globals/helpers `platform_scoop_config`, `reset_scoop()`, `read_scoop_reg()`, `write_scoop_reg()`; gpiochip ops `scoop_gpio_*`; platform probe initializes register defaults from `struct scoop_config`.

Dependencies/integration: Platform driver `"sharp-scoop"` plus GPIO subsystem. Board/platform code supplies `scoop_config` and may consume the exported global for PCMCIA linkage.

Risks/study notes: Uses legacy non-devm allocation/ioremap and optional GPIO numbering via `gpio_base`. Suspend path only saves/restores `GPWR` plus platform-defined clear/set masks, so correctness depends on platform data covering required low-power pin states.
