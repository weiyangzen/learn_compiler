# Research: sources/bpf-next/sound/hda/controllers/tegra.c

Source group: `group-004226-c94e55fa80f8`
Grouped report: `Docs/researches/groups/group-004226-c94e55fa80f8_research.md`

## `sources/bpf-next/sound/hda/controllers/tegra.c`
Purpose: platform HDA controller driver for NVIDIA Tegra SoCs.

Important symbols/configuration:
- `struct hda_tegra_soc` encodes per-SoC reset/clock topology and quirks (`has_hda2hdmi`, `input_stream`, `always_on`, `requires_init`).
- `struct hda_tegra` embeds `struct azx`, bulk resets/clocks, regs, and deferred probe work.
- `power_save` module param exists under `CONFIG_PM`.

Dependencies:
- Platform resources, reset/clock bulk APIs, runtime PM, OF matching, aligned MMIO support in shared HDA core.
- Shared `azx_*` helpers for stream/chip/codec lifecycle.

Integration role:
- SoC-specific wrapper that initializes Tegra front-end registers (`hda_tegra_init()`), then uses generic HDA probe/configure/register steps.
- OF match data selects reset/clock handling and workarounds for Tegra30/194/234/264.

Risks:
- Probe work returns silently on failure, leaving cleanup to later device teardown.
- Runtime resume has different behavior depending on `chip->running`; reset/clock sequencing is subtle.
- Tegra194 SDO override and Tegra234 input-stream workaround directly patch register-derived capabilities.

Study notes:
- Good case study in adapting `azx` to non-PCI register windows and SoC-specific capability misreporting.
