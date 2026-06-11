# Research: sources/bpf-next/drivers/hwtracing/coresight/coresight-etm4x-sysfs.c

Source group: `group-001902-6cd675dfe77f`
Grouped report: `Docs/researches/groups/group-001902-6cd675dfe77f_research.md`

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-etm4x-sysfs.c`
- Purpose: extensive sysfs configuration and inspection interface for ETMv4/ETE trace units.
- Important symbols: mode/config attributes (`mode`, `event`, `syncfreq`, `cyc_threshold`, `bb_ctrl`), comparator programming (`addr_*`), start/stop and PE comparator controls, sequencer/counter/resource selector controls, context/VMID comparators, `trctraceid`, `ts_source`, and management register groups.
- Dependencies: `struct etmv4_drvdata`/`etmv4_config`, runtime PM, PID namespace helpers, CoreSight config reset hooks, cross-CPU register reads.
- Integration role: edits the ETMv4 in-memory config used by sysfs tracing sessions and exposes raw management/ID registers in grouped sysfs directories (`mgmt`, `trcidr`).
- Notable behavior: `reset_store()` fully clears staged config, resets feature state via `cscfg_csdev_reset_feats()`, and releases the sysfs trace ID. `addr_range_store()` can mark a range include/exclude, tied to `ETM_MODE_EXCLUDE` if no explicit flag is supplied.
- Safety checks: many attributes validate hardware capability bits before accepting writes. Context-ID and VMID operations are blocked outside the init PID namespace.
- Raw register access: `coresight_etm4x_reg_show()` performs a cross-CPU call so register reads happen on the target CPU while powered; visibility filtering hides unsupported registers depending on ETM4x vs ETE and MMIO vs sysreg access.
- Risks: user-facing config space is large and stateful; incompatible combinations can be staged across multiple attributes before enable time. `addr_instdatatype_store()` only visibly handles `"instr"` in this excerpt, so non-instruction types may require code outside the shown path or remain unsupported here.
- Study notes: this file is the clearest map of what the driver considers tunable at runtime versus what is fixed/read-only capability data.
