# Research: sources/bpf-next/drivers/hwtracing/coresight/coresight-catu.h

Source group: `group-001901-0268a5f76424`
Grouped report: `Docs/researches/groups/group-001901-0268a5f76424_research.md`

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-catu.h`
- Purpose: CATU register definitions, AXI control encoding helpers, driver-private data, and inline MMIO accessors.
- Important symbols: register offsets like `CATU_CONTROL`, `CATU_SLADDRLO/HI`, `CATU_STATUS`; mode constants `CATU_MODE_PASS_THROUGH` and `CATU_MODE_TRANSLATE`; `CATU_OS_AXICTRL` encodes the cache/protection attributes used by the driver.
- `struct catu_drvdata` carries clocks, mapped base, registered `coresight_device`, IRQ slot, and spinlock.
- `CATU_REG32` and `CATU_REG_PAIR` generate relaxed 32-bit and paired 64-bit accessors against `csdev->access`.
- Study notes/risk: `coresight_is_catu_device()` gates on `CONFIG_CORESIGHT_CATU`, helper type, and subtype only; no hardware probing beyond normal registration is done here.
