# Research: sources/bpf-next/arch/powerpc/platforms/85xx/sgy_cts1000.c

Source group: `group-000842-7e2d5300d8f4`
Grouped report: `Docs/researches/groups/group-000842-7e2d5300d8f4_research.md`

## `sources/bpf-next/arch/powerpc/platforms/85xx/sgy_cts1000.c`
- Purpose/role: standalone platform driver that wires a GPIO-based power button / halt mechanism for Servergy CTS-1000.
- Key symbols/deps: `gpio_halt_probe()`, child match `"sgy,gpio-halt"` under `"fsl,qoriq-gpio"`, workqueue `gpio_halt_wq`, `ppc_md.halt`, `pm_power_off`, `orderly_poweroff(true)`.
- Risks/study notes: mutates global halt/poweroff callbacks from a module driver; remove path blindly resets them to `NULL`, which can clobber other platform poweroff handlers.
