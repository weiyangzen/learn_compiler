# Research: sources/bpf-next/sound/soc/mediatek/mt8189/mt8189-afe-clk.h

Source group: `group-004369-ad4dca61284f`
Grouped report: `Docs/researches/groups/group-004369-ad4dca61284f_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8189/mt8189-afe-clk.h`
Purpose: public clock-control interface and clock-ID namespace for the MT8189 AFE driver family.

- Important symbols/config:
  - APLL identifiers and names: `APLL1_W_NAME`, `APLL2_W_NAME`, `MT8189_APLL1`, `MT8189_APLL2`.
  - Clock-ID enum defines the index contract for `afe_priv->clk[]`; ordering must match `aud_clks[]` in the `.c` file.
  - Public API covers MCK control, APLL selection/rates, init, raw clk enable/disable helpers, and main/reg-RW clock management.
- Dependencies:
  - Forward declarations for `struct mtk_base_afe` and `struct clk`; implementation in `mt8189-afe-clk.c`.
- Integration role:
  - Shared contract consumed by other MT8189 source files when they need clock or MCK operations.
  - Encodes the clock topology as driver-visible enum values rather than opaque handles.
- Risks:
  - The header and `aud_clks[]` must stay perfectly synchronized; enum drift causes wrong clock lookups with no compile-time protection.
  - API naming is broad (`enable_main_clock`, `enable_reg_rw_clk`) but semantics are implementation-specific; misuse by callers is possible without stronger documentation.
- Study notes:
  - Read together with `mt8189-afe-clk.c`; this file is mostly the index/ABI for that implementation.
