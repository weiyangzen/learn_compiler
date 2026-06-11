# Research: sources/bpf-next/drivers/net/ethernet/wangxun/txgbevf/txgbevf_type.h

Source group: `group-002675-c6eac9e35df6`
Grouped report: `Docs/researches/groups/group-002675-c6eac9e35df6_research.md`

## `sources/bpf-next/drivers/net/ethernet/wangxun/txgbevf/txgbevf_type.h`
Purpose: VF-local constants for device IDs, queue/vector limits, and default ring/work sizes.

Important symbols/configuration:
- VF PCI IDs for SP/WX1820/AML variants.
- Hard caps: `TXGBEVF_MAX_MSIX_VECTORS = 2`, RSS/queue counts limited to 4, ring defaults `128`.

Dependencies:
- Consumed by `txgbevf_main.c`.

Integration role:
- Supplies the VF-specific sizing policy layered on top of shared `wx` VF infrastructure.

Risks:
- Very small queue/vector limits mean scaling behavior is intentionally constrained; any PF/VF negotiation changes must stay within these constants.

Study notes:
- This header is the VF counterpart to the much larger PF `txgbe_type.h`, but intentionally much narrower.
