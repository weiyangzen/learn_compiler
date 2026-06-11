# Research: sources/bpf-next/drivers/gpio/gpio-moxtet.c

Source group: `group-001311-42bd275c6693`
Grouped report: `Docs/researches/groups/group-001311-42bd275c6693_research.md`

## `sources/bpf-next/drivers/gpio/gpio-moxtet.c`
- Purpose: GPIO expander facade for Turris Mox Moxtet modules, exposing a fixed 12-line layout with some lines hardwired as inputs and others as outputs.
- Important symbols/configuration: `struct moxtet_gpio_desc` with `in_mask`/`out_mask`; currently only `TURRIS_MOX_MODULE_SFP` is described; output lines are offset by `MOXTET_GPIO_INPUTS`.
- Dependencies/integration: `moxtet_driver`; values come from `moxtet_device_read()`, cached output state from `moxtet_device_written()`, and writes from `moxtet_device_write()`.
- Risks/study notes: direction is fixed by module wiring, so unsupported direction changes return `-ENOTSUPP`; unsupported module IDs fail probe; only lines named in the masks are valid, others return `-EINVAL`.
