## `sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/uncore-cache.json`

This chunk is the tail of a perf PMU event JSON table for Intel Cascade Lake X uncore cache/CHA events. The visible entries are event descriptors consumed as data, not executable code. They define deprecated aliases for hardware performance monitoring events, mostly mapping older `UNC_H_*` names to newer `UNC_CHA_*` event names.

Important configuration fields are consistent across entries: `EventCode`, `UMask`, `EventName`, `Unit`, `Counter`, `PerPkg`, `Deprecated`, and `Experimental`. Most entries use `EventCode: "0x32"` and `Unit: "CHA"` for cross-snoop response events. Counters are `"0,1,2,3"`, indicating valid CHA counter slots. `PerPkg: "1"` marks package-scoped counting. `Deprecated: "1"` and `Experimental: "1"` are metadata flags likely used by perf tooling when presenting or filtering events.

The visible event family is `UNC_H_XSNP_RESP.*`, with variants for source/category prefixes such as `ANY`, `CORE`, `EVICT`, and `EXT`, and response suffixes such as `RSPI_FWDFE`, `RSPI_FWDM`, `RSPS_FWDFE`, `RSPS_FWDM`, and `RSP_HITFSE`. Each `BriefDescription` explicitly redirects users to the replacement `UNC_CHA_XSNP_RESP.*` event. One preceding visible entry, `UNC_H_WRITE_NO_CREDITS.MC1_SMI1`, uses `EventCode: "0x5A"` and `UMask: "0x2"`.

Dependencies are schema/tooling based: this file depends on perf’s PMU event JSON parser accepting these string-valued fields and interpreting Intel uncore event encodings. The integration role is to expose legacy Cascade Lake X uncore event names through `perf`, while steering users toward newer canonical CHA names.

Risks are mostly data-quality risks. Because these are deprecated aliases, incorrect `UMask` values or replacement names would silently mislead performance analysis. The repeated structure also creates copy/paste risk across closely related variants. Since the chunk ends with `]`, this appears to close the JSON array, but the full file start and surrounding schema context are not visible here.

Study notes: treat this as ABI-like tooling data. Event names are user-facing, so even deprecated names may need to remain stable for scripts. The `BriefDescription` replacement mapping is the key semantic content in this chunk; the numeric `EventCode`/`UMask` pairs are the key hardware-facing content.
