# Research: sources/bpf-next/drivers/gpu/nova-core/gsp/commands.rs

Source group: `group-001849-1ba715252792`
Grouped report: `Docs/researches/groups/group-001849-1ba715252792_research.md`

## `sources/bpf-next/drivers/gpu/nova-core/gsp/commands.rs`
- Purpose: concrete GSP RPC/message definitions used in current boot flow: set system info, set registry, wait for init-done, and fetch static GPU info.
- Important symbols: `SetSystemInfo`, `SetRegistry`, `RegistryEntry`, `GspInitDone`, `GetGspStaticInfo`, `GetGspStaticInfoReply`, `GpuNameError`, helpers `wait_gsp_init_done`, `get_gsp_info`.
- Dependencies: `Cmdq` traits, generated command structs from `gsp::fw::commands`, PCI device info.
- Integration role: small high-level command layer on top of `Cmdq`, currently focused on initialization.
- Risks: `SetRegistry` variable payload layout is manually built; offsets must match GSP expectations exactly. `wait_gsp_init_done` and `get_gsp_info` consume unmatched messages by looping on `ERANGE`.
- Study notes: registry keys are hardcoded policy knobs influencing reset/config-save/device-ID behavior inside GSP-RM.
