# Chunk Research: chunk_e817d2aa0ade_0001

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/snowridgex/uncore-io.json`
Line range: 1-5318

## Scope

This chunk is the first half of the Snow Ridge X uncore IO PMU event JSON table. It opens the top-level JSON array at line 1 and contains 429 visible `EventName` entries through the start of `UNC_M2P_AG0_AD_CRD_ACQUIRED1.TGR9` at the chunk boundary. The chunk is data-only: it declares perf PMU event and metric metadata, not C functions or executable control flow.

The dominant unit is `IIO` for integrated IO events, with `iio_free_running` freerun counters near the top and the beginning of `M2PCIe` credit events at the end. All entries are per-package (`PerPkg: "1"`) where that field is present.

## APIs and Data Surface

- Top-level schema fields used throughout this chunk are `EventName`, `BriefDescription`, `PublicDescription`, `EventCode`, `UMask`, `Counter`, `Unit`, `PerPkg`, and, on many IO events, `PortMask` and `FCMask`.
- The first two entries expose metric aliases `LLC_MISSES.PCIE_READ` and `LLC_MISSES.PCIE_WRITE`. Their `MetricExpr` fields aggregate four `UNC_IIO_DATA_REQ_OF_CPU.*.PART0` through `PART3` events, apply `Filter: "ch_mask=0x1f"`, and use `ScaleUnit: "4Bytes"`.
- Freerun events include `UNC_IIO_BANDWIDTH_IN.PART0_FREERUN` through `PART7_FREERUN` and `UNC_IIO_CLOCKTICKS_FREERUN`, all with `EventCode: "0xff"` and `Unit: "iio_free_running"`.
- Regular IIO programmable events cover:
  - Clockticks and PCIe completion buffer inserts/occupancy.
  - CPU-to-IO and IO-to-CPU request/data/transaction families, split by request type (`CFG_READ`, `CFG_WRITE`, `IO_READ`, `IO_WRITE`, `MEM_READ`, `MEM_WRITE`, `PEER_READ`, `PEER_WRITE`, `ATOMIC`, `CMPD`, `MSG`), direction (`BY_CPU` vs `OF_CPU`), and target (`PART0`-`PART7`, `IOMMU0`, `IOMMU1`).
  - Inbound arbitration request/won selectors, outstanding request counters, target-matched request counters, outbound issued request counters, PCIe completion request classes, and symbol-time/PWT occupancy events.
  - IOMMU event groups for lookup hits/misses, page-walk cache/cache-fill activity, interrupt/context cache events, and invalidation counts.
  - Mask-match helper events for AND/OR combinations of bus filters.
- The first `M2PCIe` events begin at line 5202. This chunk contains `UNC_M2P_AG0_AD_CRD_ACQUIRED0.TGR0` through `.TGR7`, `UNC_M2P_AG0_AD_CRD_ACQUIRED1.TGR10`, `.TGR8`, and the opening part of `.TGR9`.

## Control Flow

There is no runtime control flow in this source. The practical flow is the build-time data path:

1. `tools/perf/pmu-events/jevents.py` parses each JSON object.
2. `EventCode` becomes the base `event=...` selector unless an alternate config field is present.
3. Event attributes are appended from JSON fields: `PortMask` maps to `ch_mask=`, `FCMask` maps to `fc_mask=`, and `UMask` maps to `umask=`.
4. `Filter` is appended verbatim after generated fields, which matters for the two `LLC_MISSES.PCIE_*` metrics because their filter also sets `ch_mask`.
5. `MetricExpr` is parsed by the perf metric parser and simplified for generated metric tables.

Within the data itself, there is a repeated hardware taxonomy rather than branching logic: each event family enumerates the same semantic counter over IIO ports `PART0`-`PART7` and/or IOMMU targets, with `PortMask` selecting the lane/slot or IOMMU path and `UMask` selecting the request class.

## State and Semantics

The state modeled is uncore hardware counter selection state:

- `Counter` constrains which programmable counters can count the event. Most IIO events allow `0,1,2,3`; freerun bandwidth parts bind to fixed counters `1`-`8`, and freerun clockticks bind to counter `0`.
- `EventCode` selects the event group. Reused groups include `0xc0` for `UNC_IIO_DATA_REQ_BY_CPU`, `0x83` for `UNC_IIO_DATA_REQ_OF_CPU`, `0xc1` for `UNC_IIO_TXN_REQ_BY_CPU`, and `0x84` for `UNC_IIO_TXN_REQ_OF_CPU`.
- `UMask` selects sub-events inside a group, for example memory read/write, peer read/write, atomic, completion-with-data, message, or target class.
- `PortMask` selects PCIe parts/lanes or IOMMU targets. Visible conventions include `0x01` through `0x80` for `PART0`-`PART7`, `0x100` for `IOMMU0`, `0x200` for `IOMMU1`, and `0xff` for all parts.
- `FCMask` appears heavily on IIO fabric/request events and is emitted as `fc_mask` by perf's generator.
- `Experimental: "1"` marks many low-level events as experimental, while several aggregate/standard-looking part events omit it.

The public descriptions also encode platform topology assumptions: port masks are tied to x16/x8/x4 card lane and slot mappings. Those strings are user-facing perf descriptions, not comments.

## Dependencies

- This file depends on perf's PMU event JSON contract, especially the parser/generator in `sources/linux/tools/perf/pmu-events/jevents.py`.
- The x86 mapfile maps Snow Ridge X CPUs (`GenuineIntel-6-86`) to the `snowridgex` event directory, so these events become model-specific perf PMU data for that CPU family.
- Generated PMU names depend on `Unit`: unknown units are converted to `uncore_<lowercase unit>`, so visible units become `uncore_iio`, `uncore_iio_free_running`, and `uncore_m2pcie`.
- Metric aliases depend on event names defined later in this same file/chunk: `LLC_MISSES.PCIE_READ` and `LLC_MISSES.PCIE_WRITE` reference `UNC_IIO_DATA_REQ_OF_CPU.MEM_READ.PART0`-`PART3` and `UNC_IIO_DATA_REQ_OF_CPU.MEM_WRITE.PART0`-`PART3`.
- The JSON descriptions assume hardware counter definitions for Snow Ridge X IIO, IOMMU, PCIe, and M2PCIe blocks. The chunk does not define those hardware registers; it only names the encodings perf should program.

## Risks

- The assigned line range is not a standalone valid JSON document. It opens an array but does not close it, and the final object crosses the chunk boundary.
- A parser or report merger that treats this chunk alone as complete JSON will fail or miss fields after line 5318.
- `EventCode` casing is inconsistent (`0xC0` and `0xc0`, for example). Numeric parsing handles this, but text-based tooling should normalize values before comparison.
- `PortMask` is emitted as `ch_mask`, and `Filter` may also contain `ch_mask`. The two `LLC_MISSES.PCIE_*` metric entries contain both `PortMask: "0x01"` and `Filter: "ch_mask=0x1f"`, so generated event strings may contain overlapping channel mask settings unless the generator or consumer resolves them deliberately.
- Many events are marked `Experimental`; user-facing tools may hide, label, or treat them differently.
- Several names and descriptions differ only by direction (`BY_CPU` vs `OF_CPU`) and by units (`DWs` for data request bandwidth versus `64B cache line requests` for transaction counts). Mixing these in metrics would produce wrong units.
- The M2PCIe transgress numbering is not sorted naturally: `TGR10` appears before `TGR8` and `TGR9` in the `ACQUIRED1` group. Consumers should not assume lexical or source order equals numeric order.

## Unresolved Cross-Chunk References

- `UNC_M2P_AG0_AD_CRD_ACQUIRED1.TGR9` begins at lines 5312-5318, but its `PublicDescription`, `UMask`, `Unit`, and closing brace are on lines 5319-5322 outside the requested range.
- The rest of the `M2PCIe` event families, starting with `UNC_M2P_AG0_AD_CRD_OCCUPANCY0.TGR0`, are outside this chunk.
- The top-level JSON array closes after this chunk, so whole-file validation depends on later lines.
- Metrics at the top reference underlying `UNC_IIO_DATA_REQ_OF_CPU.*.PART*` events within this chunk, but any aggregate metrics over `PART4`-`PART7` or later M2PCIe credit families would need the remaining chunks.
