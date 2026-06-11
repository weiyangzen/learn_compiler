# Research: sources/bpf-next/drivers/gpu/drm/amd/include/sienna_cichlid_ip_offset.h

Source group: `group-001576-7c946c918e15`
Grouped report: `Docs/researches/groups/group-001576-7c946c918e15_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/sienna_cichlid_ip_offset.h`
- Purpose: SoC-specific register base map for the Sienna Cichlid AMD GPU family. It exposes both structured data (`struct IP_BASE`, `struct IP_BASE_INSTANCE`) and a fully flattened macro view for per-IP, per-instance, per-segment base offsets.
- Important symbols/configuration: `MAX_INSTANCE` is `7`, `MAX_SEGMENT` is `5`; each IP block gets a `static const struct IP_BASE ..._BASE` initializer plus matching `...__INSTx_SEGy` macros. Notable multi-instance blocks visible here are `CLK_BASE`, `UMC_BASE`, and `VCN_BASE`; most others only populate instance 0 and leave remaining entries zeroed.
- Dependencies: Pure header data; it only assumes kernel C compilation support for `__maybe_unused`. No functions or external APIs are defined here.
- Integration role: This is low-level address metadata used by driver code that needs deterministic MMIO base selection by hardware block, instance, and segment. The duplicated macro layer suggests consumers may use preprocessor arithmetic or generated register headers rather than indexing the structs directly.
- Risks: Large auto-generated table with repeated constants is easy to desynchronize if hand-edited. Zero-filled entries can mean “nonexistent” or “unused” and require callers to interpret them correctly. Some blocks share identical layouts (`DCN_BASE`/`DPCS_BASE`, `MP0_BASE`/`MP1_BASE`, `NBIO_BASE`/`PCIE0_BASE`, `GC_BASE`/`SDMA0_BASE`/`SDMA1_BASE`), so misuse of the wrong symbolic namespace would still compile.
- Study notes: Treat this as board-family ABI data, not logic. The main reading pattern is: identify IP block name, inspect populated instances, then determine which segment indexes are meaningful for that block.
