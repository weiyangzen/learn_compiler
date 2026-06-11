# Research: sources/bpf-next/drivers/fpga/dfl-fme-pr.h

Source group: `group-001301-c6092ad3f847`
Grouped report: `Docs/researches/groups/group-001301-c6092ad3f847_research.md`

## `sources/bpf-next/drivers/fpga/dfl-fme-pr.h`
- Purpose: internal declarations for FME PR child devices and platform data.
- Important symbols: `struct dfl_fme_region`, `struct dfl_fme_bridge`, and platform-data structs `dfl_fme_region_pdata`, `dfl_fme_br_pdata`, `dfl_fme_mgr_pdata`; child device names `DFL_FPGA_FME_MGR/BRIDGE/REGION`.
- Dependencies/integration: shared by FME PR management, manager, bridge, and region drivers.
- Study notes: `region_id` exists in `dfl_fme_region_pdata` but the creator in this subset does not populate it explicitly; region programming instead uses the runtime `port_id`.
- Risks: platform-data contracts are informal C structs, so producer/consumer mismatches are easy to miss at compile time.
