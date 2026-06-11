# Research: sources/bpf-next/drivers/gpu/drm/i915/display/dvo_ns2501.c

Source group: `group-001645-a16cea71a28b`
Grouped report: `Docs/researches/groups/group-001645-a16cea71a28b_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/dvo_ns2501.c`
- Purpose: DVO/I2C driver for the National Semiconductor `NS2501` panel/scaler chip, with most programming based on reverse engineering rather than a full public datasheet.
- Important symbols: large register map (`NS2501_REG*`, `NS2501_C0_*`, scaler/PLL/window registers), `struct ns2501_configuration`, `ns2501_modes[]` for exactly three hard-coded timings, `mode_agnostic_values[]`, `regs_init[]`, and `ns2501_ops`.
- Behavior: `ns2501_init()` probes low VID/DID bytes only; `ns2501_mode_valid()` accepts only `640x480@25.175`, `800x600@40`, and `1024x768@65`; `ns2501_mode_set()` pushes an initialization sequence, common magic values, then mode-specific PLL/scaler/window state.
- Dependencies: `intel_dvo_device`, Linux I2C (`i2c_transfer`), DRM logging, sleeps/delays, kernel alloc/free.
- Integration role: plugs into the legacy i915 DVO backend through `const struct intel_dvo_dev_ops ns2501_ops`; `ns2501_dpms()` depends on `ns2501_priv.conf` set by `mode_set()`.
- Risks: magic register values are only partially understood; most writes ignore failure returns; detection assumes the chip PLL is already alive; `dpms()` dereferences `ns->conf` without a local guard; connector detection is forced to connected.
- Study notes: the comments are unusually valuable here because they document inferred semantics for scaler, PLL, sync, dithering, and backlight control registers that are not obvious from the code alone.
