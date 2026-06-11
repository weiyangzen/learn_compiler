# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/sapphirerapids/uncore-io.json

Source group: `group-004520-a98fffdc63d1`
Grouped report: `Docs/researches/groups/group-004520-a98fffdc63d1_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sapphirerapids/uncore-io.json`

- Purpose: declarative PMU event catalog for Sapphire Rapids uncore IO blocks, consumed by `perf` PMU-events tooling to expose named events for IIO and M2PCIe units. The file is data-only: each object maps a human event name to raw selector fields and descriptive metadata.

- Important symbols/configuration:
  - Core schema fields are `EventName`, `EventCode`, `UMask`, `Counter`, `Unit`, with optional `PortMask`, `FCMask`, `PerPkg`, `Experimental`, `BriefDescription`, and `PublicDescription`.
  - `Unit` partitions the namespace into at least `IIO`, `iio_free_running`, and `M2PCIe`, which likely bind these records to different uncore PMU devices.
  - `Counter` is encoded as a string and often constrains usable counters (`0,1,2,3`, `2,3`, etc.); some free-running bandwidth events hard-pin a single counter number.
  - `PerPkg: "1"` appears throughout, so these are package-scoped uncore events rather than per-core events.
  - `Experimental: "1"` is common, especially on freerun, P2P, arbitration, and IOMMU-related events, signaling weaker stability or support guarantees.
  - `EventCode`/`UMask` families are reused heavily:
    - `0xff` for free-running IIO bandwidth/clocktick counters.
    - `0xc0`/`0xc1` for requests/transactions initiated by CPU toward IIO.
    - `0x83`/`0x84` for requests/transactions initiated by IIO toward CPU/memory.
    - `0x86`/`0x87`, `0x90`-`0x92` for arbitration and pipeline completion stages.
    - `0x40`-`0x43` for IOMMU/page-walk related telemetry.
    - `0x32`-`0x49` plus `0x14`-`0x1b` for M2PCIe credit accounting.

- Dependencies and integration role:
  - This file depends on the perf PMU-events JSON ingestion pipeline understanding these field names and turning them into user-facing events plus raw selector encodings.
  - The event naming convention is the main integration contract: users and scripts will reference strings like `UNC_IIO_DATA_REQ_BY_CPU.MEM_READ.PART0`.
  - `PortMask` and `FCMask` are critical integration fields for multi-port / flow-control-channel selection; many PART0-7 variants are differentiated only by those masks.
  - Free-running events under `iio_free_running` look separate from ordinary programmable `IIO` events, so higher-level tooling must select the right PMU unit and programming model.

- Visible structure / study notes:
  - The file is organized in large event families, not random entries:
    - IIO freerun bandwidth in/out and clockticks.
    - IIO completion buffer inserts and occupancy.
    - CPU-to-IIO data requests (`MEM_READ`, `MEM_WRITE`, `PEER_READ`, `PEER_WRITE`).
    - IIO-to-CPU data requests (`CMPD`, `MEM_READ`, `MEM_WRITE`, `PEER_WRITE`).
    - Transaction-count analogs of those data-volume events (`TXN_REQ_*` vs `DATA_REQ_*`).
    - IOMMU/IOTLB/PWC/cache/page-walk observability.
    - IIO inbound arbitration request / win / completion pipeline states.
    - Request target classification (`NUM_REQ_OF_CPU_BY_TGT.*`).
    - M2PCIe queue occupancy, clockticks, ordering stalls, and detailed local/remote P2P credit flow.
  - PART0-7 variants generally represent stack/lane/slot partitions; `ALL_PARTS` variants aggregate via wider `PortMask`.
  - Data events count smaller transfer quanta (`4 bytes`, `DWs` in descriptions), while transaction events count up-to-`64B` requests; both coexist for bandwidth-vs-request-shape analysis.
  - M2PCIe entries are unusually detailed around credit acquisition, rejection, occupancy, wait states, and local vs remote P2P paths, suggesting this file is important for diagnosing IO fabric backpressure.

- Risks / quality issues visible in the JSON:
  - There are clear copy-paste inconsistencies in descriptions:
    - Some `PART3`/`PART4`/`PART5`/`PART6`/`PART7` descriptions mention the wrong part number or wrong slot text.
    - Several PART4-7 `PublicDescription` strings still describe lane 0/1 or slot 0/1 instead of the higher-lane/slot mapping.
  - IOMMU/PWC naming and descriptions visibly disagree in places:
    - `UNC_IIO_IOMMU1.PWC_1G_HITS` says “2M page”.
    - `PWC_2M_HITS` says “4K page”.
    - `PWC_512G_HITS` says “1G page”.
    - `SLPWC_*` descriptions are also partially duplicated/misaligned.
  - Some event names appear semantically mismatched to descriptions, e.g. `UNC_IIO_IOMMU3.PWT_OCCUPANCY_MSB` described as global invalidation cycles.
  - Because this is ABI-like event metadata, description drift is risky even if raw encodings are correct: users may select the right event but misinterpret what it measures.
  - Counter restrictions are narrow in many families, so combining events may fail or multiplex unexpectedly if the caller ignores `Counter`.
  - Free-running `0xff` events look special-purpose; treating them like ordinary programmable events would be an integration mistake.

- Practical study takeaway: read this file as a hardware event dictionary. For each event family, anchor on `EventCode` + `UMask`, then use `PortMask`/`FCMask` to understand subdivision, and treat the prose cautiously where repeated PART descriptions or IOMMU page-size labels look internally inconsistent.
