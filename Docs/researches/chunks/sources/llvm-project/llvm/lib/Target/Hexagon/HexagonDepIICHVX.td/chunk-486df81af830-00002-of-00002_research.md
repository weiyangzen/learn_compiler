## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonDepIICHVX.td`

This chunk is TableGen scheduling itinerary data for Hexagon HVX dependent instruction classes. It defines many `InstrItinData` records keyed by hashed-looking itinerary classes such as `tc_3aacf4a8`, then starts and completes `class DepHVXItinV81` with `list<InstrItinData> DepHVXItinV81_list`.

Important symbols and configuration:
- `DepHVXItinV81`: visible architecture/version-specific itinerary container.
- `DepHVXItinV81_list`: list of `InstrItinData` records used to describe pipeline/resource behavior.
- `InstrItinData <tc_..., ...>`: associates an itinerary class with execution stages, operand latencies, and forwarding paths.
- `InstrStage<1, [...], 0>`: one-cycle stage declarations over Hexagon scalar packet slots and HVX resources.
- Slot/resource names visible here include `SLOT0`, `SLOT1`, `SLOT2`, `SLOT3`, `CVI_LD`, `CVI_ST`, `CVI_MPY0`, `CVI_MPY1`, `CVI_MPY01`, `CVI_SHIFT`, `CVI_XLANE`, `CVI_XLSHF`, `CVI_ALL`, `CVI_ALL_NOMEM`, and `CVI_ZW`.
- Forwarding classes are mostly `HVX_FWD` and `Hex_FWD`.
- Comments encode compact resource categories, e.g. `SLOT01,LOAD,VA`, `SLOT23,VX_DV`, `SLOT0123,VP_VS`, `SLOT0,NOSLOT1,STORE,VP`.

Dependencies are TableGen scheduling primitives and Hexagon/HVX processor resource definitions not shown in this chunk. The numeric vectors after stages appear to be operand/result latencies, and the forwarding vectors must stay aligned with them. The visible data depends heavily on externally defined itinerary class names like `tc_0390c1ca`.

Integration role: this file contributes machine scheduling and hazard/latency modeling for Hexagon HVX instructions. Records distinguish which packet slots and CVI units an instruction may consume, whether it interacts with load/store resources, and whether results forward through scalar Hexagon or HVX paths.

Risks:
- The table is dense and repetitive; off-by-one mistakes in latency/forwarding vector lengths are easy.
- Hashed `tc_*` names are opaque, making manual review difficult unless cross-referenced with instruction definitions elsewhere.
- Several records differ only by small latency changes, so accidental copy/paste drift could silently affect scheduling quality.
- `NOSLOT1` comments still include a `SLOT1` stage in visible records, likely modeling an exclusion or reserved constraint, but that meaning is not locally documented.
- One visible itinerary, `tc_1381a97c`, has empty latency and forwarding lists despite using `SLOT0123,4SLOT`; that may be intentional but is worth checking against generated expectations.

Study notes:
- Read each record as: itinerary class, allowed issue slots/resources, latency list, forwarding list.
- `VA`, `VX`, `VS`, `VP`, `VA_DV`, `VX_DV`, and `VP_VS` in comments map to different HVX functional-unit combinations.
- Load/store variants add `CVI_LD` or `CVI_ST` stages alongside packet slot constraints.
- `SLOT0123` records are broadly schedulable across all four slots; `SLOT23` records are restricted to high slots; `SLOT0`/`SLOT01` records model narrower issue placement.
- This chunk is partial: it closes a prior list before `DepHVXItinV81`, so earlier class context and symbol definitions are outside the provided view.
