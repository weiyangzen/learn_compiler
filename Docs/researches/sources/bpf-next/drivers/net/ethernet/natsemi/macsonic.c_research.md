# Research: sources/bpf-next/drivers/net/ethernet/natsemi/macsonic.c

Source group: `group-002601-3e16650c1e1a`
Grouped report: `Docs/researches/groups/group-002601-3e16650c1e1a_research.md`

## `sources/bpf-next/drivers/net/ethernet/natsemi/macsonic.c`
Purpose: Macintosh-specific wrapper around the shared SONIC core for onboard, Comm Slot, DuoDock, and NuBus SONIC Ethernet devices. It handles machine/card identification, register layout selection, MAC extraction, IRQ wiring, and driver registration for both `platform_driver` and `nubus_driver`.

Important symbols/configuration:
- `SONIC_READ/SONIC_WRITE` wrap NuBus register access using `lp->reg_offset`; correct `dev->base_addr` and `reg_offset` must be set before any register I/O.
- `enum macsonic_type` plus `macsonic_ident()` classify Apple/Dayna/DuoDock variants.
- `mac_onboard_sonic_probe()` and `mac_sonic_nubus_probe_board()` pick DMA width (`SONIC_BITMODE16/32`), register offset, DCR bits, IRQ, and perform reset/init sequencing.
- `mac_onboard_sonic_ethernet_addr()` prefers PROM, retries bit-reversed PROM bytes, then falls back to CAM entry 15, then random MAC.
- `macsonic_netdev_ops` delegates most runtime behavior to shared SONIC routines from `sonic.c`.

Dependencies:
- Heavy dependency on `sonic.h` ABI and the inlined `sonic.c` core.
- Uses classic Macintosh/NuBus platform APIs: `nubus_*`, `macintosh_config`, `via_alt_mapping`, `hwreg_present()`, `SLOT2IRQ()`.
- Uses Linux netdev/platform/nubus/DMA APIs.

Integration role:
- Thin board-support layer that converts machine-specific discovery and wiring into the generic SONIC descriptor/rx/tx logic.
- Registers both platform and NuBus probe paths, then hands off packet I/O to shared SONIC code.

Risks:
- Probe logic is heuristic and hardware-specific; wrong `reg_offset` or DMA width would corrupt register/DMA access.
- CAM fallback for MAC retrieval only works if firmware/MacOS already initialized the card.
- `module_init()` always returns `0` even if both platform and NuBus driver registration fail; failures are only remembered in `perr/nerr` for cleanup.
- Including `sonic.c` directly means the file is tightly coupled to SONIC core internals and compile-time macros.

Study notes:
- Read this together with `sonic.c`/`sonic.h`; this file mostly establishes environment and memory/register parameters.
- The PROM bit-reversal handling is a good clue that hardware data presentation differs across boards even when register layout mostly matches.
