# Research: sources/bpf-next/drivers/hwtracing/coresight/coresight-cti-sysfs.c

Source group: `group-001901-0268a5f76424`
Grouped report: `Docs/researches/groups/group-001901-0268a5f76424_research.md`

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-cti-sysfs.c`
- Purpose: Sysfs surface for CTI state, programming registers, channel/trigger operations, and dynamically generated per-connection metadata groups.
- Important symbols: static groups `coresight_cti_group`, `coresight_cti_mgmt_group`, `coresight_cti_regs_group`, `coresight_cti_channels_group`; operational attributes such as `enable`, `gate`, `inen`, `outen`, `chan_set`, `trigin_attach`; dynamic `triggersN` groups created by `cti_create_con_attr_set()`.
- Dependencies: CTI driver internals, runtime PM, sysfs helpers, `cs_off_attribute`, and signal type enums from DT bindings.
- Integration role: the CTI core passes `drvdata->ctidev.con_groups` as the CoreSight device’s sysfs groups, combining static and per-connection views.
- Risks/study notes: many writes update cached config and only write through when CTI is enabled; direct low-level register access via the `regs` group can diverge from cached state if used carelessly; `asicctl` visibility is runtime-gated on hardware support.
