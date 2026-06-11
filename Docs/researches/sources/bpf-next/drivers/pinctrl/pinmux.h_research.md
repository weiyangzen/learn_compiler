# Research: sources/bpf-next/drivers/pinctrl/pinmux.h

Source group: `group-003024-102d1a96f76c`
Grouped report: `Docs/researches/groups/group-003024-102d1a96f76c_research.md`

## `sources/bpf-next/drivers/pinctrl/pinmux.h`
- Purpose: internal header for pinmux core APIs and optional generic helper APIs.
- Important symbols: declarations for runtime pin request/free/direction helpers, map/setting conversion, debugfs dump helpers, and generic function registration/lookups under `CONFIG_GENERIC_PINMUX_FUNCTIONS`; `struct function_desc` wraps a `pinfunction` with driver-private data.
- Configuration role: extensive `#ifdef CONFIG_PINMUX` and `CONFIG_DEBUG_FS` stubs let callers compile cleanly when pinmux support is disabled.
- Dependencies: shared with core pinctrl code and individual drivers using generic function helpers.
- Risks: consumers compiled without `CONFIG_GENERIC_PINMUX_FUNCTIONS` only get `pinmux_generic_free_functions()` stub here; other generic helpers are unavailable, so driver Kconfig must select that option when needed.
- Study notes: this header documents the separation between subsystem-core APIs and optional generic registration convenience.
