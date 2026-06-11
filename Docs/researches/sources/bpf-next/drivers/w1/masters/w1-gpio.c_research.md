# Research: sources/bpf-next/drivers/w1/masters/w1-gpio.c

Source group: `group-003511-821960f945a0`
Grouped report: `Docs/researches/groups/group-003511-821960f945a0_research.md`

## `sources/bpf-next/drivers/w1/masters/w1-gpio.c`
Purpose: platform-backed 1-Wire master that bit-bangs a GPIO line and optionally drives an external pullup GPIO. Key symbols are `struct w1_gpio_ddata`, `w1_gpio_probe()`, and `w1_gpio_set_pullup()`, which hooks into `w1_bus_master.set_pullup` only when gpiolib open-drain emulation is used. Dependencies are gpiolib, device properties (`linux,open-drain`), platform bus, and core registration via `w1_add_master_device()`. Integration role: adapts board GPIO wiring into the generic W1 core. Risk/study note: the strong-pullup path sleeps in `set_pullup(…, 0)` and uses raw value forcing to override open-drain emulation; behavior depends on correct GPIO electrical setup and on the optional second GPIO being present and active-high.
