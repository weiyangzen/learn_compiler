# Research: sources/bpf-next/include/linux/siox.h

Source group: `group-003811-ff700a36cf12`
Grouped report: `Docs/researches/groups/group-003811-ff700a36cf12_research.md`

## `sources/bpf-next/include/linux/siox.h`
- Purpose: device/driver model header for the SIOX bus.
- Important symbols: `struct siox_device` with transfer sizes, status bytes, connectivity/state counters, kernfs statistic nodes, and parent master pointer; `struct siox_driver` with `probe/remove/shutdown`, `set_data`, and `get_data`; registration helpers and `module_siox_driver()`.
- Dependencies/configuration: depends on device core; implicitly also on the missing `struct siox_master` definition from elsewhere.
- Integration role: framework-managed SIOX devices are bound to protocol drivers that translate between bus payload bytes and device-specific state.
- Risks: the header has no include guard in the snippet, so it relies on external discipline; `set_data`/`get_data` explicitly exclude the status byte from caller buffers, which is easy to misuse.
- Study notes: `siox_device_synced()` and `siox_device_connected()` are declared here, indicating drivers should query framework state rather than inspect fields directly.
