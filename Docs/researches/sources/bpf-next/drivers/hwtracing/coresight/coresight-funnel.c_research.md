# Research: sources/bpf-next/drivers/hwtracing/coresight/coresight-funnel.c

Source group: `group-001903-037b207e257e`
Grouped report: `Docs/researches/groups/group-001903-037b207e257e_research.md`

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-funnel.c`
- Purpose: CoreSight funnel link driver for both static platform funnels and programmable AMBA “dynamic” funnels.
- Important symbols: `struct funnel_drvdata`, register definitions `FUNNEL_FUNCTL`/`FUNNEL_PRICTL`, link callbacks `funnel_enable()`/`funnel_disable()`, hardware helpers `dynamic_funnel_enable_hw()`/`dynamic_funnel_disable_hw()`, and sysfs attributes `priority` plus read-only `funnel_ctrl`.
- Dependencies: CoreSight framework registration (`coresight_register`, `coresight_init_driver`), device claim protocol (`coresight_claim_device_unlocked`), PM runtime, clocks, OF/ACPI discovery, and lock/unlock helpers from `coresight-priv.h`.
- Integration role: acts as a merge link (`CORESIGHT_DEV_SUBTYPE_LINK_MERG`) in a trace path. It tracks per-input-port refcounts via `in->dest_refcnt`, only claims the HW on the first active slave, and programs the port enable mask and priority register.
- Risks: `priority_store()` accepts arbitrary bitmasks with no validation against hardware width; runtime PM is required for sysfs register reads but enable/disable paths rely on higher-level framework sequencing; decrementing `dest_refcnt` assumes balanced enable/disable calls.
- Study notes: the distinction between “static” and “dynamic” is simply whether a resource/MMIO base exists. Static funnels still register as links but skip hardware programming.
