# Research: sources/bpf-next/arch/powerpc/platforms/powermac/pfunc_base.c

Source group: `group-000845-33aa4380c44b`
Grouped report: `Docs/researches/groups/group-000845-33aa4380c44b_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powermac/pfunc_base.c`
- Purpose: installs concrete platform-function handlers for mac-io GPIO/MMIO nodes and UniNorth MMIO nodes so OF “platform-do-*” programs can execute against real registers.
- Important symbols/config: GPIO IRQ adapter `macio_gpio_irq`, handler tables `macio_gpio_handlers`, `macio_mmio_handlers`, `unin_mmio_handlers`, and init entry `pmac_pfunc_base_install()`. Uses global `feature_lock` from `feature.c`.
- Dependencies: `macio_chips[]`, `uninorth_node/base`, OF child enumeration, and the generic PMF engine (`pmf_register_driver`, `pmf_do_functions`).
- Integration role: bridges OF-described platform functions into executable callbacks early in boot; suspend/resume helpers replay `PMF_FLAGS_ON_SLEEP` / `PMF_FLAGS_ON_WAKE` for registered nodes.
- Risks: handlers assume register offsets from OF are trustworthy; old-style GPIO offsets are massaged with a hard-coded `0x50` bias. IRQ enable/disable reparses the IRQ every time and ties `request_irq()` lifetime to PMF registration.
- Study notes: this file is thin glue. The important relationship is “PMF opcode parsed in `pfunc_core.c` -> handler here -> `MACIO_*`/`UN_*` register access under `feature_lock`.”
