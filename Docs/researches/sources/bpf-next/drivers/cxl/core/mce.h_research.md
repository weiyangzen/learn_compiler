# Research: sources/bpf-next/drivers/cxl/core/mce.h

Source group: `group-001253-40bdafa203ae`
Grouped report: `Docs/researches/groups/group-001253-40bdafa203ae_research.md`

## `sources/bpf-next/drivers/cxl/core/mce.h`
- Tiny configuration gate for the MCE helper. It exposes `devm_cxl_register_mce_notifier()` when `CONFIG_CXL_MCE` is enabled and otherwise provides an inline `-EOPNOTSUPP` stub.
- The file’s role is to keep `memdev.c` unconditionally callable while making MCE support compile-time optional.
- Dependency surface is minimal: only `struct device` and `struct notifier_block` consumers.
- Study note: callers must treat `-EOPNOTSUPP` as a supported “feature absent” outcome, which `cxl_memdev_state_create()` already does.
