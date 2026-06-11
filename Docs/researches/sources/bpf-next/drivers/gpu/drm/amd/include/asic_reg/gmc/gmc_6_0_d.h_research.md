# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_6_0_d.h

Source group: `group-001479-f24a2742e128`
Grouped report: `Docs/researches/groups/group-001479-f24a2742e128_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_6_0_d.h`

Purpose: this is a pure register-definition header for AMD `gmc_6_0` hardware. It exports numeric MMIO/indirect register addresses as `#define` macros, covering memory controller, address translation, VM, crossbar, PHY/training, and debug blocks. There is no executable logic here; the file is effectively part of the driver’s hardware ABI description.

Important symbols/configuration:
- `ixMC_IO_DEBUG_*`: indirect-indexed MC I/O debug registers, heavily patterned by signal group (`ACMD`, `ADDRH/L`, `CK`, `CMD`, `DBI`, `DQB*`, `EDC`, `WCK`, `WCDR`) and channel/die suffix (`D0`, `D1`).
- `ixMC_IO_DEBUG_UP_0` through `ixMC_IO_DEBUG_UP_159`: dense sequential debug index space, likely for generic micro/PHY probe points rather than named functional registers.
- `ixMC_TSM_DEBUG_*`: training/sequencer state-machine debug counters, flags, breakpoint/state capture.
- `mmATC_*`: address translation cache / ATS control and fault-status registers.
- `mmMC_*`: main memory-controller register families, including arbitration (`mmMC_ARB_*`), hub/crossbar (`mmMC_HUB_*`, `mmMC_XBAR_*`, `mmMC_XPB_*`), BIST/training/PHY (`mmMC_BIST_*`, `mmMC_SEQ_*`, `mmMC_IO_*`, `mmMPLL_*`), and power/perf blocks (`mmGMCON_*`, `mmMC_CG_*`).
- `mmVM_*`: GPU virtual-memory/L2/page-table context registers, including per-context page-table base/start/end and fault reporting.

Dependencies and integration role:
- This header depends only on the C preprocessor, but semantically depends on matching access code elsewhere that knows whether a symbol is a direct MMIO register (`mm*`) or an indexed register (`ix*`).
- It is intended to be consumed by low-level AMDGPU/DRM code that programs GMC 6.0 hardware; these constants are the stable names other source files use instead of raw addresses.
- The file is most useful together with companion mask/shift headers, because this file gives addresses only, not bitfield layouts.

Risks:
- Version coupling is strict: using `gmc_6_0` offsets against another ASIC generation would silently hit wrong hardware registers.
- `mm*` vs `ix*` access paths are easy to misuse; the names encode different programming models, but the file itself does not enforce them.
- The large generated macro surface increases copy/paste and mis-selection risk, especially among near-duplicate `D0`/`D1`, `H`/`L`, and numbered VM-context symbols.
- No type safety, namespace scoping, or comments beyond naming conventions; correctness relies on external code choosing the right register and bit definitions.

Study notes:
- Read by block prefix: `ATC`, `MC_ARB`, `MC_HUB`, `MC_SEQ`, `VM`, `XPB/XBAR`; the naming is regular enough to reconstruct subsystem boundaries quickly.
- `D0`/`D1` usually denote duplicated channel/instance copies; `*_LP` variants indicate low-power timing/control mirrors.
- VM context registers are partially sparse: some contexts have full `CNTL/CNTL2/start/end/fault` coverage, while later contexts only expose base-address entries in this file.
- Because addresses are the only payload, this header is best treated as generated hardware metadata, not hand-maintained logic.
