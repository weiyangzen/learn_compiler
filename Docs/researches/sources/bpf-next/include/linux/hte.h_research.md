# Research: sources/bpf-next/include/linux/hte.h

Source group: `group-003761-805f7e474c15`
Grouped report: `Docs/researches/groups/group-003761-805f7e474c15_research.md`

## `sources/bpf-next/include/linux/hte.h`
- Purpose: generic Hardware Timestamp Engine subsystem API for providers and consumers.
- Important symbols: edge and callback-return enums, timestamp/clock structs (`hte_ts_data`, `hte_clk_info`), callback typedefs, line descriptor structs (`hte_line_attr`, `hte_ts_desc`), provider ops/chip abstraction (`hte_ops`, `hte_chip`), and consumer/provider APIs guarded by `CONFIG_HTE`.
- Dependencies/integration: depends on the device model, OF phandle translation, and a subsystem-private `hte_device`; it mediates between timestamp-capable hardware blocks and consumers that want edge timestamps.
- Risks: consumer callbacks have split execution models: primary callback must not sleep, secondary may. Provider translation hooks (`xlate_of`, `xlate_plat`, `match_from_linedata`) define the identity model, so mismatches there would surface as wrong-line timestamps.
- Study notes: this header cleanly separates provider registration/push from consumer acquisition/request/enable paths; `hte_ts_desc` is the key token passed across the subsystem boundary.
