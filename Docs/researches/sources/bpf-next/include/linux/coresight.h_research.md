# Research: sources/bpf-next/include/linux/coresight.h

Source group: `group-003750-ec59db889528`
Grouped report: `Docs/researches/groups/group-003750-ec59db889528_research.md`

## `sources/bpf-next/include/linux/coresight.h`
Purpose: main CoreSight framework header covering device taxonomy, topology description, registration, path enablement, access abstraction, and per-device operation tables.

- Important symbols: device type/subtype enums, `struct coresight_platform_data`, `struct csdev_access`, `struct coresight_desc`, `struct coresight_connection`, `struct coresight_device`, `struct coresight_path`, `enum cs_mode`, operation tables (`coresight_ops_*`), IO helpers (`csdev_access_*`, `coresight_*read/write*`), registration/mode/claim APIs.
- Dependencies: AMBA/platform/device/clk/IO/perf/sched infrastructure plus firmware nodes and sysfs attributes.
- Integration role: this is the central framework contract between CoreSight drivers and the generic CoreSight topology/control code.
- Risks: combines topology ownership, sysfs links, perf interaction, mode arbitration, and hardware claiming. Atomic mode transitions (`coresight_take_mode`, `coresight_set_mode`) are concurrency-critical. Access helpers abstract both MMIO and callback-based register access, so misuse can break non-MMIO devices.
- Study notes: `coresight_connection` ownership is asymmetrical: source owns the connection object; destination stores sparse references. The trace ID map and sysfs/perf dual-mode support are important framework themes.
