# Research: sources/bpf-next/drivers/pinctrl/sophgo/pinctrl-sophgo.h

Source group: `group-003058-a1fcb5694e2f`
Grouped report: `Docs/researches/groups/group-003058-a1fcb5694e2f_research.md`

## `sources/bpf-next/drivers/pinctrl/sophgo/pinctrl-sophgo.h`
- Purpose: public interface/header for the Sophgo pinctrl framework.
- Important symbols: `struct sophgo_pin`, `struct sophgo_pin_mux_config`, `struct sophgo_cfg_ops`, `struct sophgo_vddio_cfg_ops`, `struct sophgo_pinctrl_data`, `struct sophgo_pinctrl`.
- Dependencies: generic Linux pinctrl/device/platform headers plus local pinctrl core headers.
- Integration role: defines the contract between the common layer and SoC backends: init hooks, validation hooks, pinconf computation/write hooks, mux write hook, and voltage/electrical lookup hooks.
- Data model: `sophgo_pinctrl_data` packages all SoC-specific tables and callback vtables used during probe and runtime.
- Risks: `pdnames`, `npds`, and `vddio_ops` are optional only by convention; visible consumers assume some entries exist when power-source or debug descriptions are used.
- Study notes: `struct sophgo_pin` is intentionally tiny so SoC-specific pin structs can be binary-searched/cast from the common layer.
