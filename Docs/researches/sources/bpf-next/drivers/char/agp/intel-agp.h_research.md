# Research: sources/bpf-next/drivers/char/agp/intel-agp.h

Source group: `group-001082-1326850bae7a`
Grouped report: `Docs/researches/groups/group-001082-1326850bae7a_research.md`

## `sources/bpf-next/drivers/char/agp/intel-agp.h`
- Purpose: register map and PCI ID header shared by Intel AGP and Intel GTT code.
- Important symbols: AGP register offsets like `INTEL_APSIZE`, `INTEL_ATTBASE`, `INTEL_AGPCTRL`; GMCH/GMS stolen-memory bitfields; GTT/PGETBL constants; many Intel host/GPU PCI IDs.
- Dependencies: consumed by both `intel-agp.c` and `intel-gtt.c`; some constants mirror chipset datasheet layout and driver-visible ABI assumptions.
- Integration role: centralizes low-level magic numbers so the two Intel drivers can share chipset detection and register programming.
- Risks: this file mixes classic AGP, GMCH, GTT, and many generation-specific macros; naming overlap (`INTEL_*`, `I8xx_*`, `I915_*`, `I965_*`) requires careful scoping when modifying code.
- Study notes: map IDs into the lookup tables in `intel-agp.c` and `intel-gtt.c`; the stolen-memory masks are especially relevant for `intel_gtt_stolen_size()`.
