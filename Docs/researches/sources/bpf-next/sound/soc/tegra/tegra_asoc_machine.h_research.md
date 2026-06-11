# Research: sources/bpf-next/sound/soc/tegra/tegra_asoc_machine.h

Source group: `group-004399-ddbe0050b7f7`
Grouped report: `Docs/researches/groups/group-004399-ddbe0050b7f7_research.md`

## `sources/bpf-next/sound/soc/tegra/tegra_asoc_machine.h`
- Purpose: Shared machine-driver metadata and probe/init declarations for Tegra board drivers.
- Important symbols: `struct tegra_asoc_data` describes per-board policy: MCLK calculator, optional codec device name, jack naming/polarity, common control/widget enabling, jack creation flags, and AC97 mode; `struct tegra_machine` stores runtime clocks, GPIOs, and jack pointers.
- Dependencies: forward declarations only; intended to be lightweight and included by multiple machine drivers.
- Integration role: Interface between generic machine code and codec/board-specific wrappers like `tegra_wm8903.c` and `tegra_wm8962.c`.
- Risks: `gpiod_ear_sel` is present but unused in visible code; `hp_jack_gpio_active_low` only has effect if a caller explicitly handles it.
- Study notes: `mclk_id` defaults matter because `tegra_machine_hw_params()` forwards it to codec `set_sysclk`.
