# Research: sources/bpf-next/drivers/mmc/core/sdio_bus.c

Source group: `group-002315-4bff6d8f1173`
Grouped report: `Docs/researches/groups/group-002315-4bff6d8f1173_research.md`

## `sources/bpf-next/drivers/mmc/core/sdio_bus.c`
Purpose: Linux device-model bus for SDIO functions, including matching, uevent/modalias generation, probe/remove/runtime-PM glue, and `sdio_func` allocation/registration. Important symbols: `sdio_bus_type`, `__sdio_register_driver()`, `sdio_unregister_driver()`, `sdio_alloc_func()`, `sdio_add_func()`, `sdio_remove_func()`, `sdio_bus_probe()`, `sdio_bus_remove()`. Dependencies: core device model, PM domains/runtime PM, OF/ACPI helpers, SDIO CIS cleanup, and card host capability flags. Integration role: turns each SDIO function into a child device with its own driver binding, separate from card-level initialization in `sdio.c`. Risks: runtime-PM reference handling is delicate in probe/remove; probe increments `sdio_funcs_probed` before calling function drivers; leaked IRQ handlers are warned and forcibly released on remove. Study notes: `sdio_func_present()` state and `get_device(&func->card->dev)` reference ownership are central to lifetime management.
