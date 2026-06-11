# Research: sources/bpf-next/drivers/thunderbolt/tb_regs.h

Source group: `group-003371-a175a2a4f3a5`
Grouped report: `Docs/researches/groups/group-003371-a175a2a4f3a5_research.md`

## `sources/bpf-next/drivers/thunderbolt/tb_regs.h`
- Purpose: register map and config-space schema for Thunderbolt/USB4 switches, ports, capabilities, adapters, hop tables, TMU, plug events, and link controllers.
- Important symbols: `TB_ROUTE_SHIFT`, `TB_MAX_CONFIG_RW_LENGTH`, capability enums (`tb_switch_cap`, `tb_port_cap`), core headers (`tb_regs_switch_header`, `tb_regs_port_header`, `tb_regs_hop`), port type enum `tb_port_type`, and many register-field macros such as `ROUTER_CS_*`, `TMU_*`, `LANE_ADP_*`, `ADP_DP_*`, `TB_LC_*`.
- Configuration details: offsets are expressed in config-space dwords; almost all field interpretation is via masks/shifts. Several structs document exact DWORD layouts, especially switch/port headers and capability blocks.
- Dependencies: `linux/types.h`; consumers rely heavily on `FIELD_PREP`, `GENMASK`, `BIT`, and low-level config read/write helpers from the wider Thunderbolt driver.
- Integration role: foundational hardware definition layer used by TMU control, tunnel credit setup, DP/USB3/PCIe adapter management, router ops, and topology parsing.
- Risks: duplicate-looking register names exist for different contexts (`ADP_DP_CS_8` appears twice); unknown/reserved bits are common; incorrect mask/shift use would corrupt hardware programming. `TB_MAX_CONFIG_RW_LENGTH` includes a FIXME, so upper-bound assumptions are intentionally conservative.
- Study notes: this is the companion to `tb_msgs.h`: `tb_msgs.h` describes packets on the control channel, while `tb_regs.h` describes the target register/config spaces those packets manipulate.
