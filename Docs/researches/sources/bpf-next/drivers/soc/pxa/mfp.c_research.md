# Research: sources/bpf-next/drivers/soc/pxa/mfp.c

Source group: `group-003290-6d674111fde8`
Grouped report: `Docs/researches/groups/group-003290-6d674111fde8_research.md`

## `sources/bpf-next/drivers/soc/pxa/mfp.c`
- Purpose: core multi-function pin (MFP/MFPR) configuration library for PXA-family SoCs.
- Important symbols: MFPR bit macros, `struct mfp_pin`, global `mfp_table[]`, APIs `mfp_config()`, `mfp_read()`, `mfp_write()`, `mfp_init_base()`, `mfp_init_addr()`, `mfp_config_lpm()`, `mfp_config_run()`.
- Dependencies/integration: depends on external pin encoding/macros from `<linux/soc/pxa/mfp.h>` and on platform code calling `mfp_init_base()` plus `mfp_init_addr()` before use. It writes MMIO directly, protected mostly by `mfp_spin_lock`.
- Risks: initialization order is critical; uninitialized tables or bad address maps will program the wrong registers. `BUG_ON()` is used for invalid pin IDs, so caller mistakes are fatal. Low-power/run reconfiguration helpers iterate without taking the spinlock, so callers must ensure safe context/serialization.
- Study notes: the file separates run-mode and low-power-mode MFPR values explicitly, including special handling when run-mode pull settings would conflict with low-power bits.
