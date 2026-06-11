# Research: sources/bpf-next/drivers/hwtracing/coresight/coresight-etm4x-cfg.c

Source group: `group-001902-6cd675dfe77f`
Grouped report: `Docs/researches/groups/group-001902-6cd675dfe77f_research.md`

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-etm4x-cfg.c`
- Purpose: bridges generic CoreSight configuration features (`cscfg`) into ETMv4 driver config storage.
- Important symbols: `etm4_cfg_map_reg_offset()`, `etm4_cfg_load_feature()`, `etm4_cscfg_register()`, mapping macros `CHECKREG` and `CHECKREGIDX`.
- Dependencies: ETMv4 driver config layout, CoreSight configuration framework types like `cscfg_feature_csdev` and `cscfg_regval_csdev`.
- Integration role: validates a feature’s requested register offsets and converts them into pointers into `drvdata->config`, so generic config-loading code can patch ETM config state safely.
- Access policy: only a constrained set of trace-capture-control registers is mappable; driver-reserved or unsafe offsets are rejected with `-EINVAL`.
- Risks: offset decoding is dense and hardware-layout dependent. A bad mapping here would redirect feature writes into the wrong config field rather than directly into hardware, so review of index/mask math matters.
- Study notes: this file does not program hardware; it only prepares feature-to-config bindings. Actual programming still happens in `coresight-etm4x-core.c`.
