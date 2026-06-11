# Research: sources/bpf-next/drivers/pinctrl/nxp/pinctrl-s32g2.c

Source group: `group-003015-5fd9fcc69f93`
Grouped report: `Docs/researches/groups/group-003015-5fd9fcc69f93_research.md`

## `sources/bpf-next/drivers/pinctrl/nxp/pinctrl-s32g2.c`
Purpose: S32G2-specific data wrapper around the common S32 core. It enumerates all exposed SIUL2 MSCR and IMCR pin IDs, declares valid ID ranges, and registers a built-in platform driver.

Important symbols/configuration: the massive `enum s32_pins` lists both output-capable MSCR pads and input-mux IMCR selectors. `s32_pinctrl_pads_siul2[]` publishes those IDs as pinctrl pins. `s32_pin_ranges_siul2[]` splits the space into six discontiguous windows, matching six MMIO resources. `s32_pinctrl_data` packages this for the common probe path. Match string is `"nxp,s32g2-siul2-pinctrl"`.

Dependencies: `pinctrl-s32.h`, OF match data, and the common `s32_pinctrl_probe()`/PM helpers from `pinctrl-s32cc.c`.

Integration role: `s32g_pinctrl_probe()` just fetches `soc_data` from match data and delegates. PM ops forward suspend/resume to the shared core.

Risks: the file is almost entirely hand-maintained numeric inventory. Any mismatch between `enum` values, `s32_pinctrl_pads_siul2[]`, `s32_pin_ranges_siul2[]`, and platform resources will break region lookup or expose wrong pins. There is no local logic to validate those tables beyond what the common core catches.

Study notes: understand this file as a hardware database, not an algorithmic driver. The distinction between MSCR pin IDs and IMCR selector IDs is central to how the common core can treat both as “pins” in DT `pinmux` arrays.
