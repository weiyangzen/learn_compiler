# Research: sources/bpf-next/drivers/gpu/drm/tegra/dpaux.h

Source group: `group-001809-14c2a05d1e7a`
Grouped report: `Docs/researches/groups/group-001809-14c2a05d1e7a_research.md`

## `sources/bpf-next/drivers/gpu/drm/tegra/dpaux.h`
Purpose: register and bitfield definitions for the Tegra DPAUX controller.

Important symbols/configuration:
- Interrupt registers/bits: `DPAUX_INTR_*`.
- AUX transaction registers: `DPAUX_DP_AUXADDR`, `DPAUX_DP_AUXCTL`, `DPAUX_DP_AUXSTAT`, FIFO windows.
- HPD config/status bits.
- Hybrid pad control bits for AUX/I2C muxing and electrical tuning.

Dependencies:
- None beyond inclusion by implementation files.

Integration role:
- Pure hardware description consumed by `dpaux.c`.

Risks:
- Command/reply encodings are opaque; any misuse in `dpaux.c` directly corrupts AUX semantics.
- Register offsets are sparse and many are word-addressed, matching the shift-by-2 MMIO access pattern in implementation.

Study notes:
- The pad-control macros line up directly with the SoC tuning values (`cmh`, `drvz`, `drvi`) selected in `dpaux.c`.
