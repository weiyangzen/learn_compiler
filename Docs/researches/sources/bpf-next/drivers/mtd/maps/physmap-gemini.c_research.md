# Research: sources/bpf-next/drivers/mtd/maps/physmap-gemini.c

Source group: `group-002332-287ca1e5bf55`
Grouped report: `Docs/researches/groups/group-002332-287ca1e5bf55_research.md`

## `sources/bpf-next/drivers/mtd/maps/physmap-gemini.c`
- Gemini-specific physmap add-on that gates every map access through pinctrl state changes and validates flash wiring from a syscon global-status register. Important symbols are `GLOBAL_STATUS`, flash type/width masks, `struct gemini_flash`, and the wrapped map ops `gemini_flash_map_*()`.
- It depends on syscon/regmap, pinctrl states `"enabled"`/`"disabled"`, and the generic physmap core calling `of_flash_probe_gemini()`. A visible design risk is the use of a single static global `gf`, so multiple Gemini flash instances would share one mutable state object.
