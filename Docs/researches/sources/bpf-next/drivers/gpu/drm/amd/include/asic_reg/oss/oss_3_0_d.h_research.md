# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/oss/oss_3_0_d.h

Source group: `group-001515-81a325e90d55`
Grouped report: `Docs/researches/groups/group-001515-81a325e90d55_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/oss/oss_3_0_d.h`

- Purpose: register address map for OSS 3.0 blocks. It defines MMIO offsets with `mm*` names and indexed/internal register offsets with `ix*` names.
- Important symbols/configuration: the layout mirrors the mask header’s subsystems: `mmIH_*`, `mmSEM_*`, `mmSRBM_*`, `mmSDMA0_*`, `mmSDMA1_*`, and `mmHDP_*`. The file also exposes dense SDMA context banks (`GFX`, `RLC0`, `RLC1`) and many HDP/XDP P2P/flush/debug registers.
- Dependencies: consumers need a matching shift/mask header to interpret individual fields. The file itself is pure numeric metadata and assumes external register read/write plumbing plus any required base-address or aperture selection logic.
- Integration role: it is the canonical source for register offsets used by the driver to address OSS hardware functions, especially interrupt routing, reset/status inspection, DMA engine setup, and HDP cache/P2P coordination.
- Risks: the header is for `OSS_3_0` while the paired mask file is `OSS_3_0_1`; that close-but-not-identical naming is a real compatibility hazard if code assumes perfect revision alignment. Because everything is raw constants, accidental writes to the wrong block or wrong engine instance are easy and would only fail at runtime.
- Study notes: the naming is highly structured. `mm` entries are the main MMIO register map; `ix` entries look like indirect/indexed register space. Address ranges also cluster by engine, which helps navigation: `0xe00`-range for IH, `0x390`-range for SRBM, `0x3400`/`0x3600` for SDMA0/1 public regs, `0x3480+`/`0x3680+` for GFX contexts, and `0xb00`/`0xc00` for HDP and HDP_XDP.
