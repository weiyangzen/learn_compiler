# Research: sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_main.c

Source group: `group-002593-03b98fcf0634`
Grouped report: `Docs/researches/groups/group-002593-03b98fcf0634_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_main.c`

Purpose: top-level platform driver for Sparx5/LAN969x switch chips. It maps MMIO targets, probes device-tree ports, initializes switch core/clocking/forwarding/subsystems, creates per-port netdev/phylink objects, and tears everything down on remove.

Important symbols/configuration:
- `sparx5_main_iomap[]` is the static target-to-offset/range map used to populate `sparx5->regs[]`; this is the driver’s MMIO layout contract.
- `is_sparx5()` and `sparx5_init_features()` classify target chip IDs and set `SPX5_FEATURE_PSFP` / `SPX5_FEATURE_PTP`.
- `sparx5_create_targets()` maps platform memory resources and derives base pointers for all `enum sparx5_target` blocks.
- `sparx5_create_port()` creates a netdev, seeds `struct sparx5_port`, initializes VLAN defaults, configures `phylink_config.supported_interfaces`, and creates phylink with `sparx5_phylink_mac_ops`.
- `sparx5_init_ram()` performs multi-block RAM initialization by writing `*_RAM_INIT` / reset bits and polling for completion.
- `sparx5_init_switchcore()` resets EACL init, ensures RAM is initialized, resets counters, and enables switch core via `HSCH_RESET_CFG_CORE_ENA`.
- `sparx5_init_coreclock()` selects supported core frequencies per chip type, programs PLL/clock-dependent registers, and updates `sparx5->coreclock`.
- `sparx5_qlim_set()` computes shared queue watermarks from `buf_size`.
- `sparx5_frame_io_init()` prefers FDMA IRQ mode, falls back to manual register-based extraction/injection IRQ mode.
- `sparx5_board_init()` optionally remaps SGPIO signal-detect sources.
- `sparx5_forwarding_init()` sets UPSIDs, enables CPU/internal ports, clears flood PGIDs, enables CPU-copy behaviors, forces FCS update on injected frames, and enables queue watermarks.
- `mchp_sparx5_probe()` is the orchestration path with staged cleanup labels; `mchp_sparx5_remove()` reverses runtime init.

Dependencies:
- Heavily depends on `sparx5_main.h` contracts: `struct sparx5`, `sparx5_ops`, constants, register helpers.
- Ties into many subsystems exposed elsewhere: netdev creation, VLAN/PGID/calendar/QoS/VCAP/MACT/stats/PTP/frame I/O/notifier registration.
- Uses device tree (`of_*`, `devm_of_phy_get`, `of_get_phy_mode`, `microchip,bandwidth`, `microchip,sd-sgpio`) as probe-time configuration source.
- `lan969x/lan969x.h` contributes alternate match data under `CONFIG_LAN969X_SWITCH`.

Integration role:
- Central glue layer connecting hardware description (`sparx5_desc`, `sparx5_regs`, `sparx5_consts`, `sparx5_ops`) to runtime driver state.
- Establishes the initialization ordering of all major subsystems; this file is the best map of runtime dependencies.
- Supports both classic Sparx5 and LAN969x-compatible variants through `device_get_match_data()` and target-specific clock/feature logic.

Risks:
- `sparx5_main_iomap[]` is large and manual; any offset/range mistake corrupts all register access.
- Probe continues past some per-port DT parsing errors using `continue`; malformed ports may silently reduce `idx` vs `port_count`.
- Cleanup ordering is critical; partial failures rely on label correctness rather than per-subsystem refcounting.
- Clock selection logic is chip-specific and partly hardcoded; unsupported combinations return errors, but defaults differ across variants.
- Frame I/O fallback behavior depends on IRQ availability and chip revision checks; failure modes can be hardware-specific.

Study notes:
- Read `mchp_sparx5_probe()` as the subsystem dependency graph.
- `sparx5_create_targets()` explains how register IDs become actual MMIO pointers used everywhere else.
- The `sparx5_ops` table is the main abstraction seam between common code and chip-family-specific implementations.
