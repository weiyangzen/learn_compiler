# Research: sources/bpf-next/drivers/gpio/gpiolib-swnode.c

Source group: `group-001316-32c25ca494de`
Grouped report: `Docs/researches/groups/group-001316-32c25ca494de_research.md`

## `sources/bpf-next/drivers/gpio/gpiolib-swnode.c`
Purpose: software-node GPIO lookup/count implementation, including special handling for undefined GPIO placeholders.

Important symbols/configuration:
- `swnode_find_gpio()`: resolves software-node GPIO references into `gpio_desc` plus native flags.
- `swnode_gpio_count()`: counts indexed references.
- `swnode_get_gpio_device()`: resolves backing controller by fwnode, with fallback-to-label workaround.
- Optional undefined sentinel: `swnode_gpio_undefined`, registered under `CONFIG_GPIO_SWNODE_UNDEFINED`.

Dependencies/integration:
- Uses generic firmware-node reference args, software-node API, gpiolib descriptor lookup, and property naming iteration.
- Supports generic consumer lookup paths parallel to ACPI/OF.

Risks:
- Contains a documented workaround: matching controller by label when no real fwnode attachment exists. That is explicitly described as API abuse and future cleanup target.
- Like ACPI/OF helpers, descriptor lifetime vs temporary `gpio_device` reference has a FIXME.

Study notes:
- Software-node references are expected to provide 2 args: line number and native GPIO flags.
- `-ENOTCONN` is treated specially as “provider node exists but not registered yet”, converted to `-EPROBE_DEFER`.
