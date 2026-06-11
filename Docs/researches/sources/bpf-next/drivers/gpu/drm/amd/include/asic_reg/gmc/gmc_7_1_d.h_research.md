# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_7_1_d.h

Source group: `group-001481-270f4e10d21e`
Grouped report: `Docs/researches/groups/group-001481-270f4e10d21e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_7_1_d.h`

Purpose: this header is a pure register map for AMD GMC 7.1 hardware. It assigns numeric MMIO/indexed-register offsets to symbolic names used by DRM/AMDGPU code when programming the memory controller, VM, ATC/IOMMU-facing logic, arbitration, hub/xbar routing, training, debug, and performance counters.

Important symbols/configuration:
- `mm*` macros are direct register offsets, grouped implicitly by hardware block: `MC_ARB_*` (memory arbitration/timing/credits), `MC_CITF_*` (client interface), `MC_HUB_*` (hub request/write datapath accounting), `MC_RPB_*` (request/pipe buffer), `MC_XPB_*` and `MC_XBAR_*` (crossbar/routing/P2P BAR mapping), `MC_VM_*` and `VM_*` (framebuffer aperture and GPU virtual memory), `ATC_*` (address translation cache / ATS / VMID-PASID mapping), `GMCON_*` (power-gating / register-save control), `MC_SEQ_*`, `MC_IO_*`, `MPLL_*`, `DLL_*`, `MC_DLB_*` (DRAM sequencing, PHY training, debug, DLL/MPLL, loopback/BIST).
- `ix*` macros are indexed subregister selectors used with debug index/data ports such as `mmMC_SEQ_TSM_DEBUG_INDEX`/`DATA` and `mmMC_SEQ_IO_DEBUG_INDEX`/`DATA`.
- The file also exposes perf counter plumbing through `*_PERFCOUNTER_*`, `*_PERF_MON_*`, and result-control registers, which are relevant for low-level diagnostics and profiling.
- Virtual memory coverage is split between MC-facing aperture/base registers (`mmMC_VM_*`) and global VM engine control (`mmVM_*`), including context page-table base addresses, invalidate request/response, and protection fault reporting.

Dependencies:
- This file depends only on the C preprocessor and include guards; there are no types, structs, or inline helpers.
- Its practical dependency is on driver code that knows the correct access path for each offset: plain MMIO for `mm*` addresses and indexed access sequences for `ix*` tables.

Integration role:
- Acts as ABI-like hardware metadata for the driver: other source files include it to replace raw numeric constants with stable symbolic register names.
- Supports hardware init, memory training, VM setup, interrupt/fault diagnosis, power management, and performance/debug tooling for the GMC 7.1 ASIC family.
- Because these values encode silicon register layout, this header is part of the driver’s binary-tooling boundary: wrong values would misprogram hardware rather than merely miscompute software state.

Risks:
- No field masks/shifts are present here, so correct use depends on companion headers or call sites knowing bit layouts; offset names alone do not prevent misuse.
- The file is very large and repetitive, which raises maintenance risk for copy/paste or generation errors that are hard to spot in review.
- Similar prefixes (`MC_VM_*` vs `VM_*`, `mm*` vs `ix*`, many `*_D0`/`*_D1` lane variants) make accidental cross-block or cross-lane register selection plausible.
- The header appears declarative only; there is no local validation that offsets are unique, ordered, or matched to the right ASIC stepping.

Study notes:
- Read this as a block directory rather than line-by-line. Start from high-level groups: arbitration/hub/xbar, VM/ATC, then DRAM sequencer/PHY/debug.
- Track the naming suffixes: `_D0`/`_D1` usually indicate data slices or channels; `_LP` indicates low-power variants; `CNTL/CFG/STATUS/DEBUG/RSLT` describe lifecycle role.
- Indexed debug flows are important: `mm...DEBUG_INDEX` selects an `ix...` entry, then `mm...DEBUG_DATA` exposes the value. This pattern is central for PHY/TSM inspection.
- For any later code reading, treat these macros as hardware contract constants, not logic; the interesting behavior will be in call sites that sequence writes, polls, and bitfield composition.
