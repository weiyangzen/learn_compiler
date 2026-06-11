# Research: sources/bpf-next/drivers/net/dsa/mv88e6xxx/chip.h

Source group: `group-002370-1cfd5a74ecc7`
Grouped report: `Docs/researches/groups/group-002370-1cfd5a74ecc7_research.md`

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/chip.h`

- Purpose: internal contract and state definition for the `mv88e6xxx` driver family. It declares chip/model metadata, runtime state, hardware table entry formats, subsystem ops vtables, capability helpers, and small locking/access helpers used by `chip.c` and family-specific implementation files.
- Important symbols/configuration:
  - Global limits/constants: `EDSA_HLEN`, `MV88E6XXX_N_FID`, `MV88E6XXX_N_SID`, PVT/GPIO limits, default FIDs `MV88E6XXX_FID_STANDALONE` and `MV88E6XXX_FID_BRIDGED`.
  - Identification enums: `mv88e6xxx_model`, `mv88e6xxx_family`, `mv88e6xxx_edsa_support`.
  - Core descriptors:
    - `struct mv88e6xxx_info`: per-model static capabilities and register layout.
    - `struct mv88e6xxx_ops`: very large vtable covering reset, PHY/MDIO, port config, stats, VTU/STU/ATU, GPIO, AVB/PTP, phylink, TCAM, etc.
    - `struct mv88e6xxx_chip`: all runtime state, including locks, IRQ state, buses, devlink/PTP/timestamp resources, per-port state, policy/MST/TCAM/FID bookkeeping.
  - Table entry/state structs: `mv88e6xxx_atu_entry`, `mv88e6xxx_vtu_entry`, `mv88e6xxx_stu_entry`, `mv88e6xxx_hw_stat`, `mv88e6xxx_tcam_entry`.
  - Per-port/runtime helpers: `struct mv88e6xxx_port`, `struct mv88e6xxx_port_hwtstamp`, `struct mv88e6xxx_mst`, `struct mv88e6xxx_policy`.
- Dependencies visible here:
  - Pulls in kernel IDR, VLAN, IRQ, GPIO, kthread, LED, PHY, PTP/timecounter, and DSA types; that makes this header the shared glue between networking, timing, GPIO, and switchdev subsystems.
  - Forward declarations isolate family-specific implementations behind ops interfaces rather than cross-including implementation headers.
- Integration role:
  - `chip.c` uses this header as the canonical driver object model.
  - Family-specific source files plug implementations into `struct mv88e6xxx_ops`, while generic code queries `mv88e6xxx_info` and `mv88e6xxx_chip` to decide what paths are legal.
  - The inline helpers (`mv88e6xxx_has_stu`, `mv88e6xxx_has_pvt`, `mv88e6xxx_num_ports`, `mv88e6xxx_reg_lock`, etc.) encode common capability and locking conventions.
- Risks and design constraints:
  - The ops surface is wide; adding a feature usually requires both a capability signal in `mv88e6xxx_info` and correct NULL-safe dispatch in generic code.
  - Locking rules are only partly documented here; `reg_lock` is central, but `stats_mutex`, PPU state, and async work items add more concurrency surfaces.
  - `struct mv88e6xxx_chip` is dense and long-lived; incorrect initialization/teardown ordering can leak resources or leave stale IRQ/PTP/MDIO state.
  - Several semantics are encoded implicitly by zero/non-zero fields, e.g. `global2_addr` implies LAG/PVT-related capability in some helpers, `max_sid` implies STU presence.
- Study notes:
  - Treat `struct mv88e6xxx_info` plus `struct mv88e6xxx_ops` as the family ABI inside the driver.
  - When reading generic code, map every `chip->info->...` and `chip->info->ops->...` access back to this header first; it clarifies whether logic is capability-based, model-based, or port-state-based.
  - `struct mv88e6xxx_chip` is the quickest way to understand which subsystems the driver owns: MDIO, IRQ, PHY polling, stats, PTP, mirroring, devlink regions, MST/FID/TCAM, and per-port LED/timestamp/policy state.
