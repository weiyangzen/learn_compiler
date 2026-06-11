## `sources/binutils-gdb/sim/frv/model.c`

This chunk is a large, table-driven timing model for the FR-V simulator. It defines `static const INSN_TIMING ..._timing[]` arrays per CPU variant, mapping each `FRVBF_INSN_*` opcode to a model callback such as `model_fr550_add` and a small execution-resource tuple using variant-specific unit enums like `UNIT_FR550_U_INTEGER` or `UNIT_FR500_U_BRANCH`. The visible chunk finishes one generic/earlier table, then shows substantial portions of `fr550_timing`, `fr500_timing`, `tomcat_timing`, and the start of `fr400_timing`.

Important symbols/configuration visible here:
- `INSN_TIMING`: per-instruction timing record type.
- `FRVBF_INSN_*`: instruction/opcode IDs used as table keys.
- `model_<variant>_<insn>`: per-variant modeling hooks; these likely encode instruction-specific scheduling/latency behavior beyond the unit tuple.
- `UNIT_<variant>_U_*`: execution resources, with fine-grained categories on newer cores:
  - `fr550`: `U_INTEGER`, `U_IDIV`, `U_IMUL`, `U_BRANCH`, `U_TRAP`, `U_CHECK`, `U_FLOAT_*`, `U_MEDIA_*`, `U_COMMIT`, cache/TLB units, etc.
  - `fr500`: similar but with different specialization such as `U_BARRIER`, `U_MEMBAR`, `U_FLOAT_DUAL_*`, `U_MEDIA_*`.
  - `tomcat`: almost everything collapses to `UNIT_TOMCAT_U_EXEC`, indicating a much simpler timing/resource model.
  - `fr400`: intermediate granularity, with explicit integer/load/store/branch/trap units but many `N*` forms falling back to `U_EXEC`.
- The resource tuple is usually `{ unit, 1, 1 }`, but some `fr550` entries use `{ ..., 1, 3 }`, showing longer occupancy/throughput for selected dual-float ops such as `FDCMPS`, `FMAS`, `FMSS`, `CFMAS`, `CFMSS`, and several `FD*`/`NFD*` operations.

Dependencies and integration role:
- This code depends on opcode definitions, unit-enum definitions, model callback declarations, and the `INSN_TIMING` layout from elsewhere in the simulator.
- Its integration role is central to instruction scheduling/performance simulation: the simulator can choose a timing table by target core and then derive functional-unit usage and variant-specific behavior from these arrays.
- The strong naming regularity suggests these tables are likely generated or maintained in lockstep with instruction-set descriptions and simulator model code.

Variant-specific study notes:
- `fr550` is the richest visible model. It distinguishes many microarchitectural resources and explicitly models branch, trap, check, float convert/div/sqrt/compare, media subfamilies, and cache/TLB/control instructions.
- `fr500` also has detailed units, but several classifications differ from `fr550`. Examples visible here:
  - `BAR` and `MEMBAR` use dedicated `U_BARRIER`/`U_MEMBAR` on `fr500`, but generic `U_EXEC` on `fr550`.
  - Many dual-float operations on `fr500` use dedicated `U_FLOAT_DUAL_*` units with `{1,1}`, while `fr550` often maps related ops either to `U_EXEC` or to `{1,3}` on special dual-float resources.
  - `LDQ`/`STQ` families are modeled as GR/FR load-store on `fr500`, but often as generic `U_EXEC` on `fr550`.
- `tomcat` appears intentionally coarse: almost every opcode, including loads, stores, branches, FP, media, and checks, uses the same `U_EXEC` unit. That implies a functional but low-fidelity model.
- `fr400` starts with a more differentiated model than `tomcat`, but less specialized than `fr550`/`fr500`.

Risks:
- The tables are extremely repetitive and manually error-prone if not generated. A single wrong unit or callback silently changes simulator timing for one opcode/core combination.
- Cross-core inconsistencies are hard to audit because semantic differences and simplifications are mixed together in raw initializer data.
- The visible pattern relies on exact positional alignment between `FRVBF_INSN_*`, callback names, and units; missing or misordered entries would be easy to introduce and hard to spot in review.
- Because this is only a partial file view, correctness of table coverage, ordering guarantees, and consumer logic cannot be verified from the chunk alone.

Study pointers:
- Compare one opcode family across cores to understand modeling philosophy: branches (`BRA` family), barriers/cache ops (`BAR`, `MEMBAR`, `ICI`, `DCI`), FP dual ops (`FDCMPS`, `FMAS`, `FDADDS`), and media ops (`MQ*`, `MC*`, `MMUL*`).
- Pay attention to `N*`, `C*`, `F*`, `FC*`, `MQ*`, and `MD*` prefixes; the tables show these naming conventions are meaningful for timing/resource selection.
- If researching simulator behavior, the next useful artifacts would be the `INSN_TIMING` struct definition and the code that selects/consumes these timing arrays.
