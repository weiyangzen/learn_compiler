# Research: sources/bpf-next/drivers/pinctrl/pinctrl-palmas.c

Source group: `group-003021-14b590216d8c`
Grouped report: `Docs/researches/groups/group-003021-14b590216d8c_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-palmas.c`
- Purpose: TI Palmas/TPS65913/TPS80036 PMIC pinctrl driver, centered on mux-option selection and per-pin pull/open-drain configuration rather than GPIO service.
- Important symbols: `struct palmas_pingroup` encodes one-pin groups, mux register location, and up to four selectable `opt[]`; `struct palmas_pin_info` ties a mux option to optional pull-up/down and open-drain metadata; `palmas_pinctrl_set_mux()` and `palmas_pinconf_get()/set()` are the core operations.
- Configuration model: functions are exposed both as abstract named functions (`gpio`, `led`, `usb_psel`, etc.) and direct mux options (`opt0`..`opt3`). Probe reads the hardware mux state into `pins_current_opt[]`, which pinconf later uses to decide which option-specific registers are valid.
- Dependencies/integration: depends on the parent `struct palmas` MFD device and its register helpers `palmas_read()`/`palmas_update_bits()`. DT compatibles select either `tps65913_pingroups` or `tps80036_pingroups`; DT booleans `ti,palmas-enable-dvfs1/2` toggle PAD3 DVFS bits during probe.
- Risks: pinconf behavior is heavily conditional on the currently selected mux option, so a pin may support pull/open-drain in one mode and reject it in another; `palmas_pinctrl_desc` is a shared static descriptor whose `.name` is overwritten at probe; unsupported combinations fail at runtime rather than being prevalidated.
- Study notes: read the macro-generated metadata top-down: group name arrays -> `palmas_pin_function[]` -> `pin_*_info` capability objects -> `tps65913_pingroups`/`tps80036_pingroups`. That chain explains almost all behavior.
