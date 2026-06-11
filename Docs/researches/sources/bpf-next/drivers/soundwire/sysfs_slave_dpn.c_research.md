# Research: sources/bpf-next/drivers/soundwire/sysfs_slave_dpn.c

Source group: `group-003299-09f5f6559989`
Grouped report: `Docs/researches/groups/group-003299-09f5f6559989_research.md`

## `sources/bpf-next/drivers/soundwire/sysfs_slave_dpn.c`
- Purpose: builds per-port SoundWire slave sysfs groups named `dp<N>_src` / `dp<N>_sink`, exposing `sdw_dpn_prop` fields as read-only attributes.
- Important symbols: `struct dpn_attribute` carries port index `N`, direction `dir`, and a `format_string`; macro families `sdw_dpn_attr()` and `sdw_dpn_array_attr()` generate `show` handlers plus allocators; `SDW_DPN_ATTRIBUTES` is a hard-coded count guard.
- Data flow: `sdw_slave_sysfs_dpn_init()` walks `slave->prop.source_ports` and `sink_ports`, then `add_all_attributes()` allocates an attribute array and registers one sysfs group per active DPN.
- Dependencies: Linux device/sysfs APIs, `devm_*` lifetime management, SoundWire core types (`struct sdw_slave`, `struct sdw_dpn_prop`), and bit iteration via `for_each_set_bit`.
- Integration role: pure observability/debug surface for SoundWire topology/property discovery; no write paths and no protocol control.
- Risks: `sprintf()` is used repeatedly into sysfs buffers; kernel sysfs buffers are bounded, but array attributes can still be easy to overrun conceptually if property sizes grow. The manual `SDW_DPN_ATTRIBUTES` count must stay synchronized with `add_all_attributes()` edits or init fails with `-EINVAL`.
- Study notes: mapping from logical port number `N` to `dpn[i]` depends on the bit order of `source_ports`/`sink_ports`, not direct indexing.
