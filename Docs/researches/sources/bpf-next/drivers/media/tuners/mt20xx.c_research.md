# Research: sources/bpf-next/drivers/media/tuners/mt20xx.c

Source group: `group-002239-a77921359a54`
Grouped report: `Docs/researches/groups/group-002239-a77921359a54_research.md`

## `sources/bpf-next/drivers/media/tuners/mt20xx.c`
- Purpose: shared Microtune legacy tuner driver covering older parts `MT2032` and `MT2050`, with a common `microtune_attach()` entrypoint that probes chip ID and installs the appropriate tuner ops.
- Important symbols/config: module params `optimize_vco`, `tv_antenna`, `radio_antenna`, and `debug` alter tuning behavior. `struct microtune_priv` stores `tuner_i2c_props`, `xogc`, and cached frequency.
- MT2032 path: `mt2032_compute_freq()` computes LO1/LO2 divider fields for a two-conversion tuner and fills a register image; `mt2032_spurcheck()` only logs detected spurs and always returns success, so avoidance is incomplete. `mt2032_set_if_freq()` writes selective register windows, retries PLL init via `LINT`, and optionally runs `mt2032_optimize_vco()`. TV/radio wrappers choose IF2 and input-frequency scaling.
- MT2050 path: `mt2050_set_if_freq()` computes divider/numerator fields for a simpler LO plan, writes six tuning bytes, and selects antenna via `mt2050_set_antenna()`. TV/radio wrappers differ mainly by IF2 choice and antenna source.
- Initialization/probing: `microtune_attach()` reads a 21-byte register block, extracts company/part/rev codes, dispatches to `mt2032_init()` or `mt2050_init()`, then fills `fe->ops.tuner_ops.info.name`.
- Dependencies/integration: uses the older `tuner-i2c.h` abstraction and `analog_parameters` rather than newer `set_params` DTV properties. Exports `microtune_attach()` as the only public API.
- Risks: mostly analog/legacy code with partial spur handling, manual register packing, and sparse error handling. `microtune_attach()` leaks `priv` on unsupported parts because it returns `NULL` without freeing after the default case. Frequency unit conversions vary by mode (`*62500`, `*125/2`) and need careful tracing.
- Study notes: this file shows the pre-modern Linux tuner style: chip autodetect by register dump plus frontend-op replacement, with substantial hardware knowledge encoded inline.
