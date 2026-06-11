## `sources/llvm-project/llvm/lib/Target/X86/X86SchedBroadwell.td`
Purpose: Broadwell-specific LLVM TableGen scheduling model for X86. It defines issue width, ROB-like buffer sizes, load/mispredict costs, port topology, per-instruction `WriteRes` mappings, and special-case scheduling predicates used by the machine scheduler and cost heuristics.

- Key model config is `BroadwellModel`: `IssueWidth = 4`, `MicroOpBufferSize = 192`, `LoadLatency = 5`, `MispredictPenalty = 16`, `LoopMicroOpBufferSize = 50`, `CompleteModel = 0`.
- Core resources are ports `BWPort0`..`BWPort7`, grouped into mixed execution/address/store sets such as `BWPort23`, `BWPort237`, `BWPort0156`; `BWPortAny` models the 60-entry unified scheduler.
- `BWDivider` and `BWFPDivider` model serialized divide/sqrt resources; comments admit inconsistent usage for integer divide.
- `ReadAdvance` rules define operand readiness after loads and int-to-fp transfers; Broadwell tunes vector-load readiness to `5/5/6` cycles for scalar/XMM/YMM-like categories.
- `BWWriteResPair` is the main abstraction: it emits register and folded-load variants for a `SchedWrite`, automatically adding load port pressure, latency, and micro-ops to the folded form.
- The file maps a very large set of generic X86 scheduling classes (`WriteALU`, `WriteFAdd`, `WriteVecLogic`, `WriteCvt*`, gathers, AES, fences, system ops, etc.) onto Broadwell resources via `WriteRes`, `X86WriteRes`, `InstRW`, and `SchedAlias`.
- Late-file `BWWriteResGroup*` definitions handle instruction-pattern exceptions not covered cleanly by generic write classes, often via `instregex`; these are effectively hand-authored overrides for ABI-relevant opcodes like calls, shifts, gathers, x87 ops, string ops, and system instructions.
- Integration role: this file plugs into LLVM’s X86 backend scheduling tables, sharing generic symbols and predicates defined elsewhere (`X86FoldableSchedWrite`, `ZeroIdiomPredicate`, `IsCMOV...`, `IsSETA...`, `Write*` classes).
- Important behavior tweaks include zero-idiom modeling (`BWWriteZeroLatency`, `BWWrite*ZeroIdiom*` variants), CMOV/SETCC extra-uop handling when both Z and C flags are used, and explicit `IsZeroIdiomFunction` dependency-breaking declarations.
- Risks: the file is long and manually curated, so drift between comments and numbers is easy; exception groups and regex-based mappings are hard to audit; divide/resource comments already show some modeling inconsistency; `CompleteModel = 0` means unknown opcodes fall back to defaults rather than being exhaustively modeled.
- Study notes: read this in layers: machine model and ports first, then `BWWriteResPair`, then broad instruction families, then exception groups, then zero-idiom/predicate variants. Comparing it to Haswell shows Broadwell is mostly a tuned sibling model rather than a totally new structure.

## `sources/llvm-project/llvm/lib/Target/X86/X86SchedHaswell.td`
Purpose: Haswell scheduling model for LLVM X86, with explicit note that it also carries definitions for instructions not natively supported by Haswell because KNL reuses this model. It is both a microarchitecture description and a compatibility scheduling table.

- `HaswellModel` sets `IssueWidth = 4`, `MicroOpBufferSize = 192`, `LoadLatency = 5`, `MispredictPenalty = 16`, `LoopMicroOpBufferSize = 50`, `CompleteModel = 0`.
- Port topology mirrors Haswell’s 8-port design with `HWPort0`..`HWPort7` plus grouped resources like `HWPort23`, `HWPort237`, `HWPort0156`; `HWPortAny` again models a 60-entry unified scheduler.
- `ReadAdvance` differs from Broadwell for vector loads: `ReadAfterVecLd/XLd/YLd = 5/6/7`, so load-to-use tuning is slightly longer.
- `HWWriteResPair` is the main generator for register vs folded-load forms, just like Broadwell; most of the file builds around this abstraction.
- A large fraction of the file assigns generic X86 `Write*` classes to Haswell ports. Visible differences from Broadwell include some wider latencies, different port mixes, and explicit “Unsupported = 1” comments for ZMM/AVX-512-like forms that still need scheduling entries for KNL reuse.
- The file contains a substantial “Exceptions” block with helper `SchedWriteRes` classes (`HWWriteP0`, `HWWrite2P01`, etc.) and many `InstRW` overrides for opcodes that do not fit the generic write-class mapping.
- Haswell-specific special handling includes `HWFastADC0` plus `HWWriteADC`, modeling the immediate-zero optimization for certain `ADC/SBB ri8` forms via `MCSchedPredicate<CheckAll<...>>`.
- Zero-idiom modeling mirrors Broadwell: `HWWriteZeroLatency`, `HWWrite*ZeroIdiom*`, and `IsZeroIdiomFunction` annotate dependency-breaking idioms so the scheduler can model rename-based elimination.
- CMOV/SETCC variants with both Z and C flag dependencies are modeled with extra uops/latency through `HWCMOVA_CMOVBE*` and `HWSETA_SETBE*` variants.
- Integration role: this is a foundational X86 backend scheduling source that other models and consumers reuse indirectly; it depends heavily on generic backend definitions (`Write*`, `InstRW`, predicates, `X86WriteRes`, `X86FoldableSchedWrite`) not shown here.
- Risks: mixed goals make it harder to reason about accuracy, because unsupported instructions are intentionally modeled here for another CPU family; comments like `TODO: Why isn't the HWDivider used?` and commented-out write resources show known rough edges; the large exception table is brittle and regex-heavy.
- Study notes: separate “true Haswell” behavior from “compatibility entries for reuse.” For understanding, compare the generic top half against Broadwell, then inspect the Exceptions block for the cases that needed manual correction beyond the shared pattern.

## `sources/llvm-project/llvm/lib/Target/X86/X86SchedIceLake.td`
Purpose: Ice Lake scheduling model for LLVM X86. The header explicitly says it is mainly copied from `X86SchedSkylakeServer.td` and intended for iterative refinement toward Sunny/Cypress Cove modeling, so this file is both an active model and a transitional fork.

- `IceLakeModel` is materially newer/wider: `IssueWidth = 6`, `MicroOpBufferSize = 352`, `LoadLatency = 5`, `MispredictPenalty = 14`, `LoopMicroOpBufferSize = 50`, `CompleteModel = 0`.
- Resource model expands to 10 ports: execution on `ICXPort0/1/5/6`, loads/address on `ICXPort2/3`, store addresses on `ICXPort7/8`, store data on `ICXPort4/9`. Group resources like `ICXPort49`, `ICXPort78`, `ICXPort0156` encode this topology.
- `ICXPortAny` still uses `BufferSize = 60`, but now spans all 10 ports; `ICXDivider` and `ICXFPDivider` model divide resources.
- `ICXWriteResPair` keeps the same register/folded-load abstraction pattern as Haswell/Broadwell, but mappings reflect Ice Lake’s widened machine and AVX-512-era instruction set.
- The file covers generic integer/fp/vector writes plus a large AVX-512 mask/gather/scatter/conflict-detection surface through many `InstRW` groups such as `K*`, `VPCONFLICT*`, `VEXPAND*`, `VCOMPRESS*`, EVEX gathers/scatters, and ZMM-specific zero-idioms.
- Integration role is broader than older models: besides classic X86 scheduling classes, it maps many EVEX/ZMM instruction spellings directly via regex-heavy `InstRW` groups, suggesting this file is a major scheduling source for AVX-512-capable Intel targets.
- Zero-idiom handling is extended for XMM/YMM/ZMM forms: `ICXWriteFZeroIdiom{,Y,Z}`, `ICXWriteVZeroIdiomLogic{X,Y,Z}`, `ICXWriteVZeroIdiomPSUB`, and `IsZeroIdiomFunction` include EVEX spellings like `VXORPSZrr`, `VPXORDZrr`, and `VPSUB*Z*`.
- CMOV/SETCC special cases remain, but on Ice Lake they cost fewer resources than Haswell/Broadwell because the base `WriteCMOV`/`WriteSETCC` model is leaner.
- Visible dependency issue: `WriteIMulHLd` adds `SkylakeServerModel.LoadLatency` instead of `IceLakeModel.LoadLatency`. If intentional, it is opaque here; if accidental, it is a copy/paste hazard.
- Other risks are explicit in the header: the model is acknowledged as a copy needing iterative improvement. The file is also extremely long, hand-tuned, and regex-driven, which raises maintenance and verification cost, especially for EVEX gather/scatter/conflict groups.
- Study notes: start with the architectural deltas from Haswell/Broadwell (6-wide decode, 10 ports, separate store-address/store-data resources), then study `ICXWriteResPair`, then the AVX-512-specific `InstRW` groups. The most important conceptual shift is that this file is not just a latency table; it is a dense port-pressure model for modern vector and mask instructions.
