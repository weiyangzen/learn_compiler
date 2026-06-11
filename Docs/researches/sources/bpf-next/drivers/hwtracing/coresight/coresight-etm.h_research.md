# Research: sources/bpf-next/drivers/hwtracing/coresight/coresight-etm.h

Source group: `group-001902-6cd675dfe77f`
Grouped report: `Docs/researches/groups/group-001902-6cd675dfe77f_research.md`

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-etm.h`
- Purpose: common ETM3/PTM register definitions, mode bits, and driver-private structs for the ETM3.x implementation.
- Important symbols: register offsets like `ETMCR`, `ETMCCR`, `ETMTRACEIDR`; control bits like `ETMCR_TIMESTAMP_EN`, `ETMCR_RETURN_STACK`; `struct etm_config`; `struct etm_drvdata`; access helpers `etm_writel()` and `etm_readl()`.
- Dependencies: CoreSight private infrastructure, optional CP14 register access helpers, Linux MMIO accessors.
- Integration role: `struct etm_config` is the in-memory image programmed by the ETM3.x core driver and edited by the ETM3.x sysfs interface. `struct etm_drvdata` ties hardware access, capability discovery, trace ID state, and configuration together.
- ABI/tooling relevance: register constants and bitfields are the hardware programming contract for ETM3/PTM blocks.
- Risks: dual access path (`use_cp14` vs MMIO) means ordering/barrier rules matter; the helpers log invalid CP14 accesses but otherwise continue. `ETM_MODE_ALL` includes external mode bits from shared CoreSight headers, so callers must understand the wider mode namespace.
- Study notes: `etm_set_default()`, `etm_config_trace_mode()`, and `get_etm_config()` are declared here and form the main policy hooks used by ETM3.x core/sysfs code.
