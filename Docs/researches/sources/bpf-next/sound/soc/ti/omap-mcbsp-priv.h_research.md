# Research: sources/bpf-next/sound/soc/ti/omap-mcbsp-priv.h

Source group: `group-004400-f41738d8791f`
Grouped report: `Docs/researches/groups/group-004400-f41738d8791f_research.md`

## `sources/bpf-next/sound/soc/ti/omap-mcbsp-priv.h`
Private McBSP hardware header: register-number enum, bitfield macros, cache-aware MMIO helpers, platform capability checks, and core private structs `omap_mcbsp_reg_cfg` and `omap_mcbsp`. It is the internal contract used by `omap-mcbsp.c` and `omap-mcbsp-st.c` for register caching, DMA/QoS state, sidetone attachment, and SoC-specific register sizing/stepping. Dependencies include platform data `asoc-ti-mcbsp.h` and generic kernel types. Risks are maintainability and field-encoding misuse because many macros encode raw register values; cache correctness depends on all writes going through `omap_mcbsp_write()`. Study notes: `MCBSP_READ_CACHE` is central to start/stop sequences, and `free` means “reserved state” rather than memory ownership.
