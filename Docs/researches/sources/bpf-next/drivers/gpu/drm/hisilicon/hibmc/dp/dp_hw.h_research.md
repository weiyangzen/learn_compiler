# Research: sources/bpf-next/drivers/gpu/drm/hisilicon/hibmc/dp/dp_hw.h

Source group: `group-001644-c20453cb184c`
Grouped report: `Docs/researches/groups/group-001644-c20453cb184c_research.md`

## `sources/bpf-next/drivers/gpu/drm/hisilicon/hibmc/dp/dp_hw.h`
- Purpose: public DP hardware API and top-level DP object definitions for the Hibmc DRM driver.
- Important symbols/config: `struct hibmc_dp` embeds DRM encoder/connector/AUX plus `dp_dev`, MMIO base, debug colorbar config, IRQ status; enums define HPD state and colorbar patterns.
- Dependencies: DRM core types, DP helper headers, opaque `struct hibmc_dp_dev` defined elsewhere.
- Integration role: shared contract between DP implementation files and the main Hibmc DRM driver.
- Risks/study notes: header exposes only the outer DP wrapper; most link/AUX/SERDES state is hidden in `hibmc_dp_dev`, so understanding training/HPD requires companion files.
