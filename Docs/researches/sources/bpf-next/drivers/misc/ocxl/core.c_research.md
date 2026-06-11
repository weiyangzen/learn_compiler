# Research: sources/bpf-next/drivers/misc/ocxl/core.c

Source group: `group-002308-daba3d22370e`
Grouped report: `Docs/researches/groups/group-002308-daba3d22370e_research.md`

## `sources/bpf-next/drivers/misc/ocxl/core.c`
- Purpose: top-level OCXL function and AFU discovery/configuration/orchestration.
- Important symbols: reference helpers `ocxl_afu_get/put()`, function open/close `ocxl_function_open()/close()`, AFU fetch/list accessors, internal allocation/configuration routines for functions and AFUs.
- Dependencies: IDR, PCI, OCXL config/link/pasid/actag subsystems, device model, `ocxl_internal.h`.
- Integration role: initializes one `ocxl_fn` per PCI function, reads function config, allocates global actag/PASID resources, sets up TL/link, discovers AFUs by index, configures each AFU, maps MMIO, and activates AFUs.
- Resource model: function-level actag/PASID capacity is assigned first, then subdivided among AFUs; each AFU keeps its own config, actag slice, PASID slice, MMIO ranges, and list linkage.
- Risks: enabling the PCI device happens before full validation; some failure paths continue after AFU init errors and just skip the broken AFU; MMIO BAR reservation is reference-counted per function and must stay balanced across AFU setup/teardown.
- Study notes: `ocxl_function_open()` is the main enumeration entrypoint; pairing this with `config.c`, `context.c`, and `file.c` gives the full OCXL control flow.
