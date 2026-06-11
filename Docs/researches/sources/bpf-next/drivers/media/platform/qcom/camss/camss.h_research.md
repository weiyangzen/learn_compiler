# Research: sources/bpf-next/drivers/media/platform/qcom/camss/camss.h

Source group: `group-002196-5d62f6ac5df9`
Grouped report: `Docs/researches/groups/group-002196-5d62f6ac5df9_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/camss/camss.h`
Purpose: Top-level CAMSS shared types, resource schemas, version enums, and helper prototypes.

Important symbols/configuration:
- `CAMSS_RES_MAX` and `CAMSS_INIT_BUF_COUNT` size several resource arrays and initial buffer programming behavior.
- `struct camss_subdev_resources` is the generic per-block resource schema used extensively in `camss.c`.
- `enum camss_version` enumerates supported SoC families and drives many version checks in VFE code.
- `struct camss_resources` aggregates all per-SoC tables and counts.
- `struct camss` is the driver root, holding media/V4L2 devices, subdevice arrays, wrapper MMIO, interconnect paths, and resource pointer.
- `struct camss_async_subdev` stores parsed sensor interface data from DT.
- `struct camss_clock` and `struct parent_dev_ops` define shared clock metadata and parent-child control hooks.

Dependencies:
- Includes all major subsystem headers: CSID, CSIPHY, ISPIF, VFE, format handling.

Integration role:
- Central schema header shared by the entire CAMSS driver stack.

Risks:
- Array limits are fixed compile-time constants; resource authors must stay within them.
- Function declarations include `camss_vfe_get/put`, but the visible implementation names are `vfe_parent_dev_ops_get/put` and `vfe_get/vfe_put`; users should verify call sites carefully.

Study notes:
- Read this header alongside `camss-vfe.h` to understand how CAMSS root state and per-VFE state fit together.
