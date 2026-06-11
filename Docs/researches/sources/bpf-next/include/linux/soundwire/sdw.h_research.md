# Research: sources/bpf-next/include/linux/soundwire/sdw.h

Source group: `group-003814-19aee54b28b9`
Grouped report: `Docs/researches/groups/group-003814-19aee54b28b9_research.md`

## `sources/bpf-next/include/linux/soundwire/sdw.h`
This is the primary in-kernel SoundWire core API: it defines bus/slave/master property models, stream/runtime objects, driver callback tables, and most controller/slave management entry points. Important structures include `sdw_slave_prop`, `sdw_master_prop`, `sdw_slave`, `sdw_bus`, `sdw_master_ops`, `sdw_master_port_ops`, and `sdw_stream_runtime`; the header also encodes MIPI ID extraction macros, stream state enums, lane/port limits, and many behavioral flags/quirks. Integration role is broad: controller drivers populate `sdw_bus` and master ops, codec/peripheral drivers register `sdw_driver` plus `sdw_slave_ops`, and stream orchestration uses the stream add/prepare/enable APIs. Risks are concurrency and state-machine related: completions, mutexes, per-port readiness, clock-stop handling, bank switching, and CONFIG-gated stubs mean callers must respect sequencing and be prepared for disabled-API failure paths.
