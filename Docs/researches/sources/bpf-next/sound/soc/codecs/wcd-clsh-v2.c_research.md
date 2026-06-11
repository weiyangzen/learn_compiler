# Research: sources/bpf-next/sound/soc/codecs/wcd-clsh-v2.c

Source group: `group-004327-427e5031a723`
Grouped report: `Docs/researches/groups/group-004327-427e5031a723_research.md`

## `sources/bpf-next/sound/soc/codecs/wcd-clsh-v2.c`
Purpose: implements the Class-H/Class-AB power-control state machine for Qualcomm WCD codecs, with separate flows for older parts (`< WCD937X`) and “v3” parts (`>= WCD937X`).

Important symbols/configuration:
- `struct wcd_clsh_ctrl` tracks current state/mode, refcounts for flyback/buck/CLSH blocks, codec version, and owning `snd_soc_component`.
- Exported API: `wcd_clsh_ctrl_alloc/free`, `wcd_clsh_ctrl_get_state`, `wcd_clsh_ctrl_set_state`, `wcd_clsh_set_hph_mode`.
- Register/mask macros encode codec-specific analog power, flyback, buck, and headphone-path controls.
- State handlers are split by sink: `*_state_ear`, `*_state_hph_l`, `*_state_hph_r`, `*_state_lo`, `*_state_aux`.
- Hardware sequencing is delay-heavy: `usleep_range(100/500/1000us)` appears throughout and is part of the functional contract.

Dependencies/integration:
- Uses ASoC register helpers (`snd_soc_component_update_bits`) and mode/state enums from `wcd-clsh-v2.h`.
- Pulled into codec drivers like `wcd9335.c`, which call it from DAPM DAC/PA event hooks to raise/lower power rails before/after audio path activation.

Risks:
- Refcount fields (`flyback_users`, `buck_users`, `clsh_users`) are not lock-protected here; callers must serialize.
- Underflow is only clamped for `clsh_users`; `buck_users`/`flyback_users` can go negative logically if mispaired.
- `req_state` is passed through many helpers but unused, suggesting API/history baggage.
- Mode validation is inconsistent across handlers; unsupported combinations mostly log and return.

Study notes:
- Read this as “power-rail orchestration,” not audio routing.
- The key split is v2/v3 behavior: v3 uses different registers and adds `force_iq_ctl`.
- Headphone enable paths program K1 coefficients and CLSH RX path bits; disable paths must unwind in reverse order.
