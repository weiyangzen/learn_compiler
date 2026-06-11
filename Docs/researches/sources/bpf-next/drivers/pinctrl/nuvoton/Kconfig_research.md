# Research: sources/bpf-next/drivers/pinctrl/nuvoton/Kconfig

Source group: `group-003014-f748f94f3aab`
Grouped report: `Docs/researches/groups/group-003014-f748f94f3aab_research.md`

## `sources/bpf-next/drivers/pinctrl/nuvoton/Kconfig`
- Kconfig for Nuvoton pinctrl families. It exposes `PINCTRL_WPCM450`, `PINCTRL_NPCM7XX`, `PINCTRL_NPCM8XX`, and `PINCTRL_MA35D1`, with `PINCTRL_MA35` as a hidden common dependency bucket.
- The symbols pull in the expected kernel subsystems: `PINMUX`, `PINCONF`, generic pinctrl helpers, GPIO support, IRQ-chip integration, and for some families `MFD_SYSCON`.
- `PINCTRL_MA35` is intentionally not user-visible and is selected by `PINCTRL_MA35D1`; that split matches the code layout where `pinctrl-ma35.c` is common logic and `pinctrl-ma35d1.c` is the SoC frontend.
- Integration role is purely build-time. The Makefile uses these symbols to decide which objects are compiled into the kernel or modules.
- Study note: there is a policy difference across families. `WPCM450` and `NPCM8XX` are `tristate`, `NPCM7XX` and `MA35D1` are built-in `bool`, so module support is intentionally uneven.
- Risk surface here is low; the main thing to verify in follow-up is that each `select` set matches what the corresponding driver actually uses.
