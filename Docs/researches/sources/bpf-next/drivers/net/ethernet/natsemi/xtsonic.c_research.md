# Research: sources/bpf-next/drivers/net/ethernet/natsemi/xtsonic.c

Source group: `group-002601-3e16650c1e1a`
Grouped report: `Docs/researches/groups/group-002601-3e16650c1e1a_research.md`

## `sources/bpf-next/drivers/net/ethernet/natsemi/xtsonic.c`
Purpose: Xtensa XT2000 platform wrapper for the shared SONIC core. It probes a fixed onboard SONIC, validates revision, extracts MAC, allocates descriptor memory, wires IRQ/memory resources, and registers a `platform_driver`.

Important symbols/configuration:
- Overrides `SONIC_RBSIZE` from 1520 to 1524 because Xtensa 32-bit EOBC semantics differ from the generic header comment.
- `SONIC_READ/SONIC_WRITE` directly dereference `dev->base_addr` as 32-bit register space.
- `known_revisions[]` uses silicon revision matching instead of MAC prefix heuristics.
- `sonic_probe1()` reserves MMIO region, resets/programs the chip enough to read CAM MAC, sets `lp->dma_bitmode = SONIC_BITMODE32`, allocates descriptors, and initializes netdev ops/watchdog.
- `xtsonic_open()/xtsonic_close()` just request/free IRQ around `sonic_open()/sonic_close()`.

Dependencies:
- Includes `sonic.h` and inlines `sonic.c`.
- Uses platform resource APIs plus Xtensa/arch helpers and external board NVRAM helpers declared but not used in the shown code.

Integration role:
- Minimal platform shim adapting XT2000 fixed hardware to generic SONIC core behavior.
- Owns resource reservation/release and platform-driver lifecycle.

Risks:
- Hardcoded MMIO access model assumes 32-bit register space and exact Xtensa board mapping.
- Probe reads MAC from CAM after reset, assuming loader/firmware initialized it.
- Overriding `SONIC_RBSIZE` changes core behavior for this translation unit only; that split is easy to miss when comparing against `sonic.c` and `sonic.h`.

Study notes:
- Compare with `macsonic.c` to see how the same SONIC core is reused across very different bus/platform arrangements.
- The local `SONIC_RBSIZE` override is the main platform-specific gotcha.
