# Research: sources/bpf-next/drivers/soc/mediatek/mtk-mutex.c

Source group: `group-003289-147066e38e74`
Grouped report: `Docs/researches/groups/group-003289-147066e38e74_research.md`

## `sources/bpf-next/drivers/soc/mediatek/mtk-mutex.c`
Purpose: display/VPP mutex driver for programming MediaTek hardware synchronization blocks.

Important symbols/config:
- Massive SoC-specific mapping tables translate `DDP_COMPONENT_*` IDs and abstract MDP mutex module indices into hardware bit positions.
- Core handle API: `mtk_mutex_get/put`, `prepare/unprepare`, add/remove component, enable/disable, acquire/release.
- Supports optional CMDQ-based enable via `mtk_mutex_enable_by_cmdq()`.
- `DISP_REG_MUTEX_MOD()` handles SoCs with module bits extending past 32 by switching between MOD0/MOD1 registers.

Dependencies/integration:
- Depends on clock, MMIO, public `mtk-mutex.h`, `mtk-mmsys.h`, and optional CMDQ DT metadata.
- Matched by many `mediatek,*-disp-mutex` and `*-vpp-mutex` compatibles, with driver behavior table-driven.

Risks/study notes:
- `DDP_COMPONENT_DSI1` in `mtk_mutex_add_comp()` maps to `MUTEX_SOF_DSI0`; if intentional, it is a shared timing source assumption, otherwise it is suspicious.
- `mtk_mutex_prepare()` always calls `clk_prepare_enable(mtx->clk)` even for `no_clk` variants where probe never fetched a clock; that depends on callers not invoking prepare on such SoCs or on `clk` being safely NULL.
- Tables are the real ABI here; wrong component-to-bit mapping breaks synchronization silently.
