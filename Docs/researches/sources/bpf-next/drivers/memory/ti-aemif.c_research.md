# Research: sources/bpf-next/drivers/memory/ti-aemif.c

Source group: `group-002277-bbf4fdccc7d7`
Grouped report: `Docs/researches/groups/group-002277-bbf4fdccc7d7_research.md`

## `sources/bpf-next/drivers/memory/ti-aemif.c`
- Purpose: TI asynchronous EMIF driver that programs per-chip-select bus timings and configuration from device tree, then instantiates child devices after setup.
- Important symbols: shift/mask macros encode/decode `A1CR` fields; `struct aemif_cs_data` stores per-CS timing/config; `aemif_check_cs_timings()` validates field ranges; `aemif_set_cs_timings()` updates timing bits; `of_aemif_parse_abus_config()` converts DT nanosecond values into register counts via `aemif_calc_rate()`.
- Dependencies: Linux clock, MMIO, OF/platform APIs, exported public header `linux/memory/ti-aemif.h`, and child population through `of_platform_populate()`.
- Integration role: serves as a parent timing/config controller for async devices attached under child DT nodes; it ensures timing registers are programmed before the child drivers probe.
- Risks: CS numbering depends on `cs_offset` for DA850 compatibility; `if (!of_property_read_u32(...)) if (val == 16)` has intentionally narrow bus-width handling and leaves other widths untouched; timing validation only checks timing fields, not `asize`/mode combinations.
- Study notes: this driver is mostly DT-to-register translation plus exported helper APIs for runtime timing changes by other kernel code.
