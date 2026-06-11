# Research: sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_io.h

Source group: `group-002488-2f0142133a45`
Grouped report: `Docs/researches/groups/group-002488-2f0142133a45_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_io.h`

This header is the driver’s minimal MMIO abstraction layer.

Important symbols and configuration:
- `wr32(a, reg, value)` and `rd32(a, reg)` wrap `writel`/`readl` against `hw_addr + reg`.
- `rd64(a, reg)` uses `readq` with `<linux/io-64-nonatomic-lo-hi.h>` included to provide 64-bit access support on 32-bit kernels.
- `i40e_flush(a)` forces a posted-write flush by reading `I40E_GLGEN_STAT`.

Dependencies and integration role:
- Used throughout the driver wherever direct register IO is needed, including HMC programming and ethtool register dumps.

Risks and study notes:
- `rd64` is explicitly based on nonatomic low/high helpers; readers should not assume atomic 64-bit MMIO semantics on 32-bit systems.
- `i40e_flush()` hardcodes `I40E_GLGEN_STAT` as the serialization read target, so write ordering assumptions depend on that register remaining safe/readable.
