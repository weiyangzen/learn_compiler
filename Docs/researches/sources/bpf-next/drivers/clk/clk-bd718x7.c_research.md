# Research: sources/bpf-next/drivers/clk/clk-bd718x7.c

Source group: `group-001094-1135f0e3bc6f`
Grouped report: `Docs/researches/groups/group-001094-1135f0e3bc6f_research.md`

## `sources/bpf-next/drivers/clk/clk-bd718x7.c`
- Purpose: PMIC 32 kHz output clock driver for several ROHM BD718xx/BD72720 chips, exposing a single firmware-independent gate-like clock.
- Important symbols/configuration: chip-specific register constants (`BD71815_REG_OUT32K`, etc.), `struct bd718xx_clk`, `bd71837_clk_set()`, simple prepare/unprepare/is_prepared ops, and `bd71837_clk_probe()` selecting register/mask by `platform_device_id`.
- Dependencies: ROHM MFD/regmap infrastructure, platform driver core, CCF/OF clock provider APIs.
- Integration role: obtains parent regmap from the PMIC parent device, registers one child clock named `"bd718xx-32k-out"` (or DT override), and exposes it to DT consumers.
- Risks: naming is historical (`bd71837_*`) but the driver handles multiple chips; enable path writes `0xffffffff` masked by `regmap_update_bits()`, which is fine but stylistically broad; all behavior depends on the platform device ID table rather than OF matching in this file.
- Study notes: minimal driver. The key thing to remember is that it is a PMIC-controlled output gate, not a programmable-rate clock.
