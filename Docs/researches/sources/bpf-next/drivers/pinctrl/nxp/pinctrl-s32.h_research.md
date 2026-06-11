# Research: sources/bpf-next/drivers/pinctrl/nxp/pinctrl-s32.h

Source group: `group-003015-5fd9fcc69f93`
Grouped report: `Docs/researches/groups/group-003015-5fd9fcc69f93_research.md`

## `sources/bpf-next/drivers/pinctrl/nxp/pinctrl-s32.h`
Purpose: shared definitions for the NXP S32 pinctrl family.

Important symbols/configuration: `struct s32_pin_group` extends generic `struct pingroup` with `pin_sss`, one source-signal-select value per pin. `struct s32_pin_range` describes a valid pin-ID window for one MMIO region. `struct s32_pinctrl_soc_data` packages static SoC data; `struct s32_pinctrl_soc_info` holds runtime-parsed groups/functions. Macros `S32_PINCTRL_PIN()` and `S32_PIN_RANGE()` reduce SoC table boilerplate.

Dependencies: consumers need Linux pinctrl types and a `platform_device`. The common core exposes `s32_pinctrl_probe()` plus PM helpers `s32_pinctrl_suspend()`/`resume()`.

Integration role: `pinctrl-s32g2.c` supplies `s32_pinctrl_soc_data`; `pinctrl-s32cc.c` allocates and fills `s32_pinctrl_soc_info` from DT.

Risks: `pin_sss` must stay aligned with `pingroup.data.pins`; the header does not enforce that invariant.

Study notes: this header is the conceptual map of the S32 design: static SoC inventory + DT-derived groups/functions + common core.
