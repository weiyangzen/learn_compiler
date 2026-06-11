# Research: sources/bpf-next/sound/soc/mediatek/mt8189/mt8189-afe-clk.c

Source group: `group-004369-ad4dca61284f`
Grouped report: `Docs/researches/groups/group-004369-ad4dca61284f_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8189/mt8189-afe-clk.c`
Purpose: MT8189 AFE clock-control implementation covering generic clock helpers, APLL mux/tuner sequencing, master-clock setup, top clock gating, and initial clock acquisition.

- Important symbols/config:
  - `mck_div[]` maps logical MCK IDs to mux/divider clock IDs; `MT8189_TDMOUT_BCK` has no mux (`m_sel_id = -1`).
  - `aud_clks[]` is the string table used by `devm_clk_get()`; enum order in headers must match this array exactly.
  - Helper stack:
    - exported generic wrappers: `mt8189_afe_enable_clk()`, `mt8189_afe_disable_clk()`
    - local helpers for `clk_set_rate`, `clk_set_parent`
    - top-CG translation helpers: `get_top_cg_reg/mask/on_val/off_val`
  - APLL flow:
    - `apll1_mux_setting()` / `apll2_mux_setting()`
    - `mt8189_apll1_enable/disable()`, `mt8189_apll2_enable/disable()`
    - `mt8189_get_apll_by_rate()` uses `rate % 8000` to split 44.1k vs 48k families.
- Dependencies:
  - Linux `clk`, `regmap`, `syscon`; MT8189 platform-private state from `mt8189-afe-common.h` and constants from `mt8189-afe-clk.h`/`mt8189-reg.h`.
  - Assumes tuner-field macros such as `XTAL_EN_128FS_SEL_MASK_SFT` come from the register header.
- Integration role:
  - Provides the platform’s reusable clock API for DAI drivers to request APLL/MCK resources.
  - `mt8189_init_clock()` allocates the `clk` array, resolves every named clock, forces APLL muxes back to `clk26m` via `mt8189_afe_disable_apll()`, then enables always-on peripheral clocks.
  - `mt8189_afe_enable_reg_rw_clk()`/`disable_reg_rw_clk()` provide a minimal bus/audio source path for register/SRAM access outside full-stream enablement.
- Risks:
  - Error handling is mixed quality: some functions propagate failures carefully, but `mt8189_afe_enable_reg_rw_clk()` ignores return values entirely.
  - `mt8189_afe_disable_apll()` temporarily enables mux clocks just to repoint parents; rollback assumes previous parent topology and may not preserve external changes.
  - `mt8189_mck_enable()` does not explicitly enable the underlying APLL; callers must sequence APLL activation separately.
  - `get_top_cg_*()` returning `0` on unknown `cg_type` can turn logic bugs into writes against register `0x0`.
- Study notes:
  - The file is organized around clock domains, not DAIs. Understand it in layers: raw clk API wrappers, top-CG register abstraction, APLL family control, then per-interface MCK setup.
  - The comments reveal intended sample-rate families: APLL1 for 44.1k-derived clocks, APLL2 for 48k-derived clocks.
