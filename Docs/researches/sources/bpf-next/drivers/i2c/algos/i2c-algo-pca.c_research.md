# Research: sources/bpf-next/drivers/i2c/algos/i2c-algo-pca.c

Source group: `group-001906-1e1ab6e3a03c`
Grouped report: `Docs/researches/groups/group-001906-1e1ab6e3a03c_research.md`

## `sources/bpf-next/drivers/i2c/algos/i2c-algo-pca.c`
Purpose: algorithm backend for Philips/NXP PCA9564 and PCA9665 parallel-to-I2C controllers. It drives a controller state machine through register callbacks and adapts initialization depending on detected chip type.

Important symbols: adapter callbacks/macros (`write_byte`, `read_byte`, `reset_chip`, `wait_for_completion_cb`), `pca_xfer()`, chip probe/init helpers, and exported `i2c_pca_add_bus()` / `i2c_pca_add_numbered_bus()`. Dependencies: `linux/i2c-algo-pca.h` register/struct definitions plus I2C core registration. Integration role: shared logic for platform/ISA PCA bus drivers selected via `I2C_ALGOPCA`. Risks/study notes: control flow is tightly coupled to hardware status codes (`0x08`, `0x18`, `0x38`, etc.); reset paths reapply cached timing settings, so understanding `bus_settings` persistence is important.
