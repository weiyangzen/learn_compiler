# Research: sources/bpf-next/sound/soc/meson/aiu.c

Source group: `group-004375-44c70251de79`
Grouped report: `Docs/researches/groups/group-004375-44c70251de79_research.md`

## `sources/bpf-next/sound/soc/meson/aiu.c`
- Purpose: Core Meson AIU platform driver registering CPU DAIs plus HDMI/internal-DAC codec-control components, and owning clocks/IRQs/regmap.
- Important symbols: `aiu_cpu_dai_drv[]` exposes FIFO and encoder DAIs; DAPM mux `SPDIF SRC SEL` chooses SPDIF FIFO vs I2S FIFO as encoder source; `aiu_of_xlate_dai_name()` resolves phandle arguments; platform data flags distinguish GXBB/GXL/Meson8 capabilities.
- Dependencies/integration: Central composition point for `aiu-fifo-*`, `aiu-encoder-*`, `aiu-codec-ctrl`, and `aiu-acodec-ctrl`. Uses `devm_regmap_init_mmio`, bulk clocks, named IRQs, and SoC match data.
- Risks/study notes: Error unwind uses `snd_soc_unregister_component(dev)` after partial registration; because multiple components are registered on the same device, review removal ordering if probe changes later. `aiu_cpu_component_probe()` enables I2S `PCLK` solely so a DAPM control can read/write registers.
