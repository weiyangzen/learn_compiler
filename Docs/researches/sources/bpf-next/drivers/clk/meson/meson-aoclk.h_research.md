# Research: sources/bpf-next/drivers/clk/meson/meson-aoclk.h

Source group: `group-001114-8b3538680445`
Grouped report: `Docs/researches/groups/group-001114-8b3538680445_research.md`

## `sources/bpf-next/drivers/clk/meson/meson-aoclk.h`
Purpose: declares the shared data structures and probe entry point for always-on Meson clock controllers.

Important symbols/configuration: `struct meson_aoclk_data` extends generic `meson_clkc_data` with reset metadata (`reset_reg`, `num_reset`, `reset`); `struct meson_aoclk_reset_controller` packages `reset_controller_dev`, back-pointer to AO data, and regmap; `meson_aoclkc_probe()` is the only function prototype.

Dependencies: Linux clock, platform, regmap, and reset-controller headers; `meson-clkc-utils.h` for `meson_clkc_data`.

Integration role: this header is the contract between SoC AO clock description files and the shared implementation in `meson-aoclk.c`.

Risks: the embedded `clkc_data` member is used via `container_of` in the probe path, so structure layout is ABI-significant within this subsystem.

Study notes: the key design point is that AO drivers are generic clock providers plus a lightweight reset-controller descriptor.
