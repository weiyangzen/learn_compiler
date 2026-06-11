# Research: sources/bpf-next/include/misc/ocxl.h

Source group: `group-003829-344f80096a55`
Grouped report: `Docs/researches/groups/group-003829-344f80096a55_research.md`

## `sources/bpf-next/include/misc/ocxl.h`
- Purpose: in-kernel library API for OpenCAPI function/AFU discovery, context lifecycle, interrupt management, MMIO access, and config/link setup.
- Important symbols: opaque handles (`struct ocxl_afu`, `ocxl_fn`, `ocxl_context`), config structs (`ocxl_afu_config`, `ocxl_fn_config`), endian enum, AFU/context APIs (`ocxl_function_open`, `ocxl_context_attach`, `ocxl_afu_irq_alloc`, MMIO read/write helpers), and lower-level compatibility/config helpers (`ocxl_config_*`, `ocxl_link_*`).
- Dependencies: PCI, MM, IRQ, and address-space concepts; this is kernel-internal, not a UAPI header.
- Integration role: centralizes OpenCAPI common code so device-specific AFU drivers can reuse discovery/configuration and process-element management instead of reimplementing protocol details.
- Risks: several functions expose hardware resource management directly, especially PASID/ACTAG programming and link PE insertion. Lifetime rules are nontrivial because objects are opaque and reference-counted across AFU/function/context boundaries.
- Study notes: the header mixes two abstraction levels: modern opaque-object APIs and older “compatibility with cxlflash driver” config/link helpers. Treat them as distinct layers when reading call sites.
