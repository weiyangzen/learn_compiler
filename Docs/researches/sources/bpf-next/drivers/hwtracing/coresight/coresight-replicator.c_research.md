# Research: sources/bpf-next/drivers/hwtracing/coresight/coresight-replicator.c

Source group: `group-001903-037b207e257e`
Grouped report: `Docs/researches/groups/group-001903-037b207e257e_research.md`

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-replicator.c`
- Purpose: CoreSight replicator driver for static and programmable dynamic replicators.
- Important symbols: `struct replicator_drvdata`, ID filter registers `REPLICATOR_IDFILTER0/1`, `dynamic_replicator_enable()` / `dynamic_replicator_disable()`, `replicator_enable()` / `replicator_disable()`, reset helpers, and sysfs `mgmt` exposure of the two filter registers.
- Dependencies: CoreSight claim/disclaim helpers, PM runtime/clocks, OF/ACPI matching, AMBA IDs, property lookup for `qcom,replicator-loses-context`, and simple register attribute helpers from `coresight-priv.h`.
- Integration role: registers as a split link (`CORESIGHT_DEV_SUBTYPE_LINK_SPLIT`), manages per-output-path `out->src_refcnt`, and selectively clears an ID filter register to allow trace flow on a chosen output.
- Risks: `inport` is unused in hardware helpers; context-loss recovery is heuristic (`id0==0 && id1==0`); outport validation is only a `WARN_ON`/`-EINVAL`; refcount balance again depends on framework correctness.
- Study notes: static replicators are modeled by `base == NULL`, so the same driver supports topology-only and hardware-programmable variants.
