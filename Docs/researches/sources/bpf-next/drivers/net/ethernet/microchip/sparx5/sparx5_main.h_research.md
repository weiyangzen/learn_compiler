# Research: sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_main.h

Source group: `group-002593-03b98fcf0634`
Grouped report: `Docs/researches/groups/group-002593-03b98fcf0634_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_main.h`

Purpose: shared driver header defining the Sparx5 core data model, chip/port constants, subsystem interfaces, and the low-level MMIO accessor layer used by the rest of the driver.

Important symbols/configuration:
- Chip identity and capability enums: `enum spx5_target_chiptype`, `enum sparx5_feature`, `enum sparx5_core_clockfreq`.
- Core topology constants: `SPX5_PORTS`, `SPX5_PORTS_ALL`, CPU/VD internal port IDs, PGID IDs, buffer sizes, DMA channel/count limits, PTP counts, scheduling constants.
- Runtime structs:
  - `struct sparx5_port_config` captures DT/runtime link configuration.
  - `struct sparx5_port` is the per-netdev/per-port state holder, including phylink, VLAN defaults, PTP TX queueing, and TC template list.
  - `struct sparx5_rx` / `struct sparx5_tx` describe FDMA receive/transmit state and buffer ownership.
  - `struct sparx5_phc`, `struct sparx5_mdb_entry`, `struct sparx5_mall_entry` model PTP, multicast DB, and flow-action state.
  - `struct sparx5_regs`, `struct sparx5_consts`, `struct sparx5_ops`, `struct sparx5_match_data` are the static hardware description tables.
  - `struct sparx5` is the top-level device state aggregating locks, port pointers, bridge/VLAN bitmaps, workqueues, interrupts, FDMA/PTP/VCAP/PGID state, and match data.
- Register helpers:
  - `spx5_offset()`, `spx5_addr()`, `spx5_inst_addr()` compute register addresses from generated register-model parameters.
  - `spx5_rd()`, `spx5_wr()`, `spx5_rmw()` and `*_inst_*` variants are the basic MMIO primitives used across the driver.
- Utility helpers: `sparx5_clk_period()` encodes core-clock-to-picoseconds mapping; `sparx5_is_baser()` classifies BASE-R PHY modes.

Dependencies:
- Pulls in Linux netdev, PHY/phylink, VLAN, bitmap, PTP, hrtimer, debugfs, flow offload, and FDMA API headers.
- Includes `sparx5_main_regs.h`, which must define `enum sparx5_target` values and the many register-field macros consumed by the inline accessors.
- Declares cross-file APIs for MAC table, VLAN, calendar, stats, PTP, VCAP, PGID, mirror, QoS, FDMA, packet paths, and netdev operations.

Integration role:
- Establishes the ABI within this driver directory: other `.c` files share state through `struct sparx5` / `struct sparx5_port` and call each other through the prototypes here.
- Encodes the hardware description tables and ops indirection that let a single driver support multiple chip variants.
- The accessor macros/functions are the foundation for all register-model-based code generation and MMIO access.

Risks:
- `struct sparx5` is very large and cross-cutting; lock ordering and lifetime rules are implicit rather than encoded.
- Hardware register accessors rely on caller-supplied dimensions/indices; misuse can still compile and only trigger `WARN_ON`.
- Many constants are hardware-contract values; incorrect edits would have broad behavioral impact.
- Function-pointer table `struct sparx5_ops` is only partially populated per platform in visible code; callers must know which hooks are mandatory.

Study notes:
- Start with `struct sparx5` and `struct sparx5_port`; they explain almost every subsystem touchpoint.
- The inline accessors are worth understanding early because most register macros expand into their parameter lists.
- This header doubles as a driver subsystem index: the prototype blocks show which source files own which responsibilities.
