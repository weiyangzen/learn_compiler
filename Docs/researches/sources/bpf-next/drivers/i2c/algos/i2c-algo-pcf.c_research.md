# Research: sources/bpf-next/drivers/i2c/algos/i2c-algo-pcf.c

Source group: `group-001906-1e1ab6e3a03c`
Grouped report: `Docs/researches/groups/group-001906-1e1ab6e3a03c_research.md`

## `sources/bpf-next/drivers/i2c/algos/i2c-algo-pcf.c`
Purpose: algorithm backend for PCF8584-based adapters. It performs controller init/detection, multi-message transfers, restart/stop sequencing, and basic arbitration-loss handling.

Important symbols: controller access callbacks in `struct i2c_algo_pcf_data`, `pcf_xfer()`, `pcf_init_8584()`, and exported `i2c_pcf_add_bus()`. Dependencies: public header `linux/i2c-algo-pcf.h` plus local register macro header `"i2c-algo-pcf.h"`. Integration role: reusable protocol engine for drivers such as `i2c-elektor` and `i2c-icy` that select `I2C_ALGOPCF`. Risks/study notes: timeout handling returns mixed errors (`-EINTR`, `-EREMOTEIO`, `-1`), read flow uses dummy-read semantics required by PCF8584, and LAB recovery resets the controller and assumes callers will not try further cleanup.
