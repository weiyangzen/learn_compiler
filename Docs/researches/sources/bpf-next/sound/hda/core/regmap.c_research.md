# Research: sources/bpf-next/sound/hda/core/regmap.c

Source group: `group-004227-dfb01a7435e4`
Grouped report: `Docs/researches/groups/group-004227-dfb01a7435e4_research.md`

## `sources/bpf-next/sound/hda/core/regmap.c`
- Purpose: Regmap backend that maps “pseudo-registers” onto HD-audio verbs, with caching, PM-aware raw helpers, vendor-verb extensibility, and special handling for stereo amp/coefficient accesses.
- Important symbols: reg classification callbacks `hda_volatile_reg()`, `hda_writeable_reg()`, `hda_readable_reg()`; pseudo-access helpers for stereo amps and coefficients; core callbacks `hda_reg_read()`/`hda_reg_write()`; exported lifecycle/raw APIs `snd_hdac_regmap_init()`, `*_read_raw()`, `*_write_raw()`, `*_update_raw()`, `*_sync()`.
- Dependencies/config: Built on Linux regmap, HD-audio verb constants, PM helpers `snd_hdac_keep_power_up()`/`snd_hdac_power_down_pm()`, and local `snd_hdac_exec_verb()`. Uses `REGCACHE_MAPLE`.
- Integration role: Gives codec drivers a cached register-style interface over verb transactions, including uncached reads and “initialize once” semantics for legacy setup paths.
- Risks: Verb symmetry assumptions are explicit limitations; only a subset of verbs works cleanly. `caps_overwriting` short-circuits writes/readability broadly. Power-state failures return `-EAGAIN` or silently accept writes when `lazy_cache` is enabled, so callers must understand deferred sync behavior.
- Study notes: The pseudo-register encoding matters: the code derives the verb from bits 8..19, strips GET bits for writes, and emulates compound operations like stereo gain as multiple verbs.
