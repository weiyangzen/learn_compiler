# Research: sources/bpf-next/drivers/net/ethernet/microchip/vcap/vcap_api_debugfs.h

Source group: `group-002596-b550f79cd70d`
Grouped report: `Docs/researches/groups/group-002596-b550f79cd70d_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/vcap/vcap_api_debugfs.h`
- Purpose: compile-time debugfs interface declaration with no-op stubs when `CONFIG_DEBUG_FS` is disabled.
- Important symbols: `vcap_port_debugfs()` installs per-netdev debug entries; `vcap_debugfs()` installs the per-VCAP-instance directory/files.
- Dependencies: Linux `debugfs`, `netdevice`, and the core `vcap_api.h` types.
- Integration role: thin feature gate between the main VCAP code and optional debug instrumentation.
- Risks: callers must tolerate `NULL` return from `vcap_debugfs()` and the complete absence of side effects when debugfs is disabled.
- Study notes: this header keeps production callers simple by offering identical signatures in both enabled and disabled builds.
