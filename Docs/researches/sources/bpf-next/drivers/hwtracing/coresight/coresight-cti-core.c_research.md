# Research: sources/bpf-next/drivers/hwtracing/coresight/coresight-cti-core.c

Source group: `group-001901-0268a5f76424`
Grouped report: `Docs/researches/groups/group-001901-0268a5f76424_research.md`

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-cti-core.c`
- Purpose: Core CTI/ECT driver implementing hardware programming, trigger/channel APIs, association with other CoreSight devices, and helper enable/disable semantics.
- Important symbols: `cti_write_all_hw_regs()` pushes cached config to hardware; `cti_enable_hw()`/`cti_disable_hw()` manage claim state and enable refcount; `cti_channel_trig_op()`, `cti_channel_gate_op()`, and `cti_channel_setop()` expose runtime trigger/channel manipulation; global `ect_net` tracks CTIs for association fixups.
- Integration role: CTIs register as CoreSight helpers of subtype `CORESIGHT_DEV_SUBTYPE_HELPER_ECT_CTI`; `cti_assoc_ops` are installed into the core so non-CTI CoreSight device registration/removal can establish or tear down helper associations automatically.
- Dependencies: AMBA CoreSight IDs, `coresight_cti_get_platform_data()`, sysfs link helpers, CoreSight claim/disclaim helpers, runtime PM, and topology callbacks from the core.
- Risks/study notes: association logic is name/fwnode based and depends on probe ordering fixups; `cti_enable_hw()` increments `enable_req_count` after programming, and disable refuses negative transitions, so callers must pair operations correctly.
