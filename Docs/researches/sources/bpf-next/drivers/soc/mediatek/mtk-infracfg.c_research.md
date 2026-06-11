# Research: sources/bpf-next/drivers/soc/mediatek/mtk-infracfg.c

Source group: `group-003289-147066e38e74`
Grouped report: `Docs/researches/groups/group-003289-147066e38e74_research.md`

## `sources/bpf-next/drivers/soc/mediatek/mtk-infracfg.c`
Purpose: exports infra bus-protection helpers and applies one MT8192-specific postcore workaround.

Important symbols/config:
- `mtk_infracfg_set_bus_protection()` and `...clear_bus_protection()` optionally use `regmap_update_bits()` or SET/CLR registers.
- Polls `INFRA_TOPAXI_PROTECTSTA1` until the mask is fully asserted/deasserted.
- `mtk_infracfg_init()` disables MT8192 GPU traffic routing to ACP via `MT8192_INFRA_CTRL_DISABLE_MFG2ACP`.

Dependencies/integration:
- Depends on regmap/syscon and public `linux/soc/mediatek/infracfg.h`.
- Exports helpers for power-domain or interconnect-related users elsewhere in the kernel.

Risks/study notes:
- Timeout is `jiffies_to_usecs(HZ)`, i.e. about one second on common configs; long enough to hide latency problems.
- The MT8192 workaround is unconditional if the syscon compatible exists; it is not feature-detected beyond compatible string.
