# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/skylakex/uncore-io.json

Source group: `group-004528-ca850986d614`
Grouped report: `Docs/researches/groups/group-004528-ca850986d614_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/skylakex/uncore-io.json`

Defines the Skylake Xeon uncore IIO PMU event table that `perf` can expose for PCIe/IIO traffic analysis. It is pure data: a JSON array of event descriptors mapping human-readable event names to raw PMU encodings, scope, and optional metric formulas.

- Purpose: describe inbound/outbound IIO traffic, completion-buffer activity, PCIe link/debug state, VT-d behavior, and a large compatibility layer of deprecated aliases. The top entries also define derived bandwidth-style metrics such as `LLC_MISSES.PCIE_READ` and `LLC_MISSES.PCIE_WRITE` by summing per-part events.
- Important fields/configuration: `EventName`, `EventCode`, `UMask`, `FCMask`, `PortMask`, `Counter`, `Filter`, `PerPkg`, `Unit`, `MetricExpr`, `MetricName`, `ScaleUnit`, `Experimental`, and `Deprecated`. `PerPkg: "1"` and `Unit: "IIO"` are effectively global defaults for this file’s domain. `Counter` constrains usable hardware counters; many data events split inbound (`0x83`, `0x84`) vs outbound (`0xC0`, `0xC1`) and byte-like vs transaction-like views.
- Event families visible here:
  - `UNC_IIO_DATA_REQ_BY_CPU.*` and `UNC_IIO_TXN_REQ_BY_CPU.*`: CPU/main-die initiated outbound accesses to device config, I/O, MMIO, and peer targets.
  - `UNC_IIO_DATA_REQ_OF_CPU.*` and `UNC_IIO_TXN_REQ_OF_CPU.*`: device/IIO initiated inbound accesses toward memory or peer targets.
  - `UNC_IIO_COMP_BUF_*`: completion buffer insert/occupancy counters.
  - `UNC_IIO_VTD_*`: VT-d access miss/hit/full/occupancy counters.
  - `UNC_IIO_MASK_MATCH*`, link retry/error counters, symbol time, and a `UNC_IIO_NOTHING` disable entry.
- Topology encoding: many events are replicated for `PART0`..`PART3` plus `VTD0`/`VTD1`, distinguished by `PortMask`. This makes the file sensitive to platform slot/riser layout assumptions described in `PublicDescription`.
- Integration role: this file is architecture/model-specific perf metadata for `arch/x86/skylakex`; perf’s PMU-events tooling can ingest it to present stable symbolic event names and derived metrics instead of raw encodings. It also preserves older ABI/user-facing names through many `Deprecated: "1"` aliases pointing at newer `*_DATA_REQ_*` / `*_TXN_REQ_*` names.
- Dependencies: relies on perf’s JSON event parser and on SkylakeX uncore IIO hardware honoring the specified `EventCode`/mask/filter combinations. `MetricExpr` entries depend on the referenced symbolic events being present and named consistently in the same PMU namespace.
- Risks:
  - Very large alias surface increases maintenance cost and the chance of stale duplicates.
  - Many entries are `Experimental`, so user-facing stability is intentionally weaker.
  - Semantic overlap between “DATA”, “PAYLOAD_BYTES”, “TXN”, and derived `LLC_MISSES.*` names can confuse consumers if they do not distinguish 4-byte request counting from up-to-64B transaction counting.
  - Some prose contains typos/inconsistencies (`brefer`, repeated “Part0” wording in some peer-write descriptions), which are harmless for encoding but noisy for generated docs.
  - Counter restrictions differ across families (`0,1` vs `2,3` vs all), so invalid scheduling is possible if higher layers ignore them.
- Study notes: read this file as a schema of repeated templates. First anchor the four primary raw encodings (`0x83`, `0x84`, `0xC0`, `0xC1`), then map `UMask` to access type (`MEM_READ`, `MEM_WRITE`, `PEER_*`, `CFG_*`, `IO_*`, `MSG`, `ATOMIC*`). After that, treat `PortMask` as the per-part selector and `Deprecated` entries as compatibility aliases rather than new functionality.
