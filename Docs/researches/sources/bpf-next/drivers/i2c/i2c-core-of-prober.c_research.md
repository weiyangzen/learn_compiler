# Research: sources/bpf-next/drivers/i2c/i2c-core-of-prober.c

Source group: `group-001917-917248caca0d`
Grouped report: `Docs/researches/groups/group-001917-917248caca0d_research.md`

## `sources/bpf-next/drivers/i2c/i2c-core-of-prober.c`
- Purpose: helper for board designs that describe multiple mutually exclusive I2C components in DT and need runtime selection by probing which address responds.
- Important symbols: `i2c_of_probe_component()` is the main entry; `i2c_of_probe_enable_node()` flips a DT node `status` to `"okay"` through an `of_changeset`; `i2c_of_probe_simple_*` helpers acquire/enable a regulator and/or GPIO around probing.
- Configuration/data flow: selection keys come from `struct i2c_of_probe_cfg` and optional `ops`; the code assumes node names share a common prefix `type`, live under one I2C controller, and only one real device of that type exists.
- Dependencies: OF tree walking and dynamic changesets, `of_get_i2c_adapter_by_node()`, SMBus byte reads via `i2c_smbus_xfer()`, optional regulator and GPIO consumers.
- Integration role: not part of generic I2C enumeration; intended for driver probe-time preselection before the actual component driver binds.
- Risks: global `of_find_node_by_name(NULL, type)` is broad and can misfire if unrelated nodes share the same prefix; address probing is simple SMBus byte-read only; changesets are intentionally left alive after success, so lifetime assumptions matter.
- Study notes: compare the generic `i2c_of_probe_component()` control flow with `i2c_of_probe_simple_ops`; the latter shows the intended minimal “power on, assert GPIO, probe, release GPIO early, enable DT node” usage.
