# Research: sources/bpf-next/drivers/pinctrl/renesas/core.c

Source group: `group-003037-35f758ed7a43`
Grouped report: `Docs/researches/groups/group-003037-35f758ed7a43_research.md`

## `sources/bpf-next/drivers/pinctrl/renesas/core.c`
- Purpose: shared SuperH/Renesas PFC runtime for resource mapping, register I/O, mux programming, suspend/resume state save, driver probing, and optional debug-time table validation.
- Important symbols: `sh_pfc_map_resources()`, `sh_pfc_phys_to_virt()`, `sh_pfc_read()/write()`, `sh_pfc_config_mux()`, `sh_pfc_init_ranges()`, `sh_pfc_suspend_init()`, `sh_pfc_probe()`, `sh_pfc_of_table`, `sh_pfc_id_table`, and the large `DEBUG` checker (`sh_pfc_check_info()` and helpers).
- Dependencies: platform resources, device tree match data, PSCI for suspend handling, pinctrl core registration via `sh_pfc_register_pinctrl()`, optional GPIO backend via `sh_pfc_register_gpiochip()`, and SoC tables from `sh_pfc_soc_info`.
- Integration role: the central interpreter for the SoC description files. It converts mark enums into configuration-register writes by walking `pinmux_data`, finding the target enum in `cfg_regs`, and programming the field. Probe order is pinctrl first, GPIO second.
- Risks: several hard-fail assumptions. `sh_pfc_phys_to_virt()` and raw-reg helpers `BUG()` on bad tables or unsupported widths; `gpio`-facing callers depend on SoC metadata being exact. `sh_pfc_map_resources()` also collapses any ioremap error into `-ENOMEM`, losing the original cause. IRQ values from `platform_get_irq()` are stored without per-entry validation.
- Study notes: `sh_pfc_init_ranges()` supports two table styles: modern sparse pin numbers, or legacy “pin == -1” continuous numbering. The `DEBUG` section is valuable for understanding expected SoC-table invariants: unique names/enums, non-orphan groups, drive/bias consistency, and register bit overlap checks.
