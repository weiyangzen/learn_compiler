# Research: sources/bpf-next/drivers/leds/leds-lp8501.c

Source group: `group-002066-f3d3e271288d`
Grouped report: `Docs/researches/groups/group-002066-f3d3e271288d_research.md`

## `sources/bpf-next/drivers/leds/leds-lp8501.c`
- Purpose: LP8501-specific wrapper around the common LP55xx core.
- Important symbols/config: LP8501 register map, `LP8501_PAGES_PER_ENGINE=1`, `LP8501_MAX_LEDS=9`, `lp8501_cfg`.
- Core behavior: `lp8501_post_init_device()` powers up the device, selects internal vs external clock, sets charge-pump mode and per-output power selection; `lp8501_run_engine()` stops all engines and channels on disable, otherwise delegates to `lp55xx_run_engine_common()`.
- Integration role: wires `lp55xx_probe`/`lp55xx_remove` into an `i2c_driver` with OF compatible `ti,lp8501`.
- Dependencies: `leds-lp55xx-common.h`, LP55xx platform data, I2C/OF/LED frameworks.
- Risks/study notes: `reg_exec` is mapped to `LP8501_REG_ENABLE`, so correct common-engine behavior depends on LP8501’s unusual register layout being represented properly in `lp8501_cfg`.
