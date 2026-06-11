# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_7_0_d.h

Source group: `group-001475-0c90278b1c50`
Grouped report: `Docs/researches/groups/group-001475-0c90278b1c50_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_7_0_d.h`

Purpose: a GFX7 AMDGPU register-address catalog. The file is a pure preprocessor header guarded by `GFX_7_0_D_H`; it maps symbolic MMIO/indexed-register names to numeric offsets used by low-level DRM/AMDGPU code when programming graphics, compute, command processor, cache, and debug blocks.

Important symbols/configuration: the content is organized implicitly by hardware block prefixes rather than C structure. Large groups include `mmCB_*` (color buffer/render target state), `mmCP_*`/`mmCPC_*`/`mmCPF_*`/`mmCPG_*` (command processor rings, microcode, interrupts, HQD/MQD queue state), `mmDB_*` (depth/stencil), `mmGRBM_*` (graphics register bus manager/global status), `mmPA_*` (primitive assembler, clip/setup/scissor/viewport), `mmSPI_*`/`mmSQ_*` (shader pipeline interface and shader core programming/debug/perf), `mmTA_*`/`mmTD_*`/`mmTCP_*`/`mmTCC_*`/`mmTCA_*`/`mmTCS_*` (texture/cache hierarchy), `mmGDS_*` (global data share), `mmVGT_*`/`mmIA_*`/`mmWD_*` (vertex/geometry/tessellation/draw control), plus `ix*` indexed debug register selectors. There are many alias definitions for the same address, e.g. `mmCP_RB0_BASE` and `mmCP_RB_BASE`, or stage/form-specific names sharing one opcode/debug port address such as the `mmSQ_*` instruction decode aliases at `0x237f`.

Dependencies: no code-level dependencies beyond C preprocessing, but this header clearly expects companion headers to provide bitfield masks/shifts and calling code to perform MMIO/indexed-register reads/writes. The `mm*` versus `ix*` split suggests two access mechanisms: direct register offsets and indexed debug/register-window selectors.

Integration role: this is ABI/tooling-relevant infrastructure for the driver’s hardware interface. Other AMDGPU source files will include it to emit exact register writes for queue setup, shader state, cache invalidation, perf counters, debug capture, and graphics/compute dispatch. Because the file contains only numeric constants, correctness here directly defines the hardware/software contract for GFX7 ASICs.

Risks: there is no type safety, grouping enforcement, or inline documentation per register. Misusing an address or mixing similarly named aliases can silently program the wrong block. Duplicate-value aliases are intentional for semantic convenience but increase ambiguity during audits and automated analysis. Since bitfields are not present here, consumers must combine this header with separate field-definition sources; using the address without the correct companion field layout would still compile but program invalid values.

Study notes: read by hardware domain, not linearly. Start with high-impact control planes: `CP` for ring/queue execution, `SPI`/`SQ` for shader program state, `VGT`/`PA` for draw pipeline state, and `CB`/`DB` for render/depth targets. Treat `PERFCOUNTER*`, `DEBUG*`, and `SCRATCH*` clusters as observability surfaces. The repetitive suffix patterns (`_LO`/`_HI`, `_BASE`/`_BASE_HI`, per-slot `0..7` or viewport `0..15`) reveal register families and likely arrayed hardware resources.
