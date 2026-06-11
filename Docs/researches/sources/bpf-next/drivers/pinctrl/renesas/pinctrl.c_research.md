# Research: sources/bpf-next/drivers/pinctrl/renesas/pinctrl.c

Source group: `group-003056-3f4be8516d00`
Grouped report: `Docs/researches/groups/group-003056-3f4be8516d00_research.md`

## `sources/bpf-next/drivers/pinctrl/renesas/pinctrl.c`
- **Purpose:** Generic SuperH/R-Car/R-Mobile pinctrl core (`sh-pfc`) that adapts SoC metadata (`sh_pfc_soc_info`) into Linux pinctrl, pinmux, pinconf, and optional GPIO-direction support.
- **Important symbols/configuration:** `struct sh_pfc_pinctrl` tracks pinctrl state plus per-pin runtime state (`gpio_enabled`, `mux_mark`). Core operations are `sh_pfc_func_set_mux()`, `sh_pfc_gpio_request_enable()/disable_free()`, and `sh_pfc_pinconf_{get,set}()`. Helper families cover drive-strength decoding and bias handling for R-Car and R-Mobile.
- **Dependencies/integration:** Consumes SoC description tables and callbacks from `sh_pfc.h`/SoC files (`groups`, `functions`, `pins`, `drive_regs`, `bias_regs`, `ops`). DT support converts `function`, `groups`, `pins`, and generic pinconf properties into pinctrl maps.
- **Integration role:** This is the reusable pinctrl backend for many Renesas/SuperH SoCs. SoC files supply declarative metadata; this file supplies the runtime policy, locking, mux/GPIO conflict handling, and generic pinconf plumbing.
- **Risks:** GPIO and mux ownership is mutually constrained: requesting GPIO while muxed or vice versa depends on `gpio_enabled`/`mux_mark` bookkeeping staying correct. Drive-strength conversion assumes a 24 mA full-scale model. DT mapping permits config-only nodes, but invalid combinations are rejected late.
- **Study notes:** Start from `sh_pfc_register_pinctrl()`, then read the three main interfaces separately: DT mapping, mux/GPIO ownership transitions, and pinconf helpers. Many SoC-specific behaviors are intentionally delegated through `pfc->info->ops`.
