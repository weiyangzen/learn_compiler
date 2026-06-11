# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_smn.h

Source group: `group-001510-881b5e077b18`
Grouped report: `Docs/researches/groups/group-001510-881b5e077b18_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_smn.h`

- **Purpose:** Header of `#define` constants for NBIO 7.0 SMN register addresses in the AMD DRM tree. It is a pure address map: no logic, types, or access helpers, just symbolic names for hardware registers.
- **Important symbols/configuration:**  
  - `smnCPM_CONTROL`, `smnPCIE_CNTL2`: top-level control registers.  
  - `smnPCIE_PERF_COUNT_CNTL`: global PCIe performance counter control.  
  - Families of per-counter registers such as `smnPCIE_PERF_CNTL_*`, `smnPCIE_PERF_COUNT0_*`, `smnPCIE_PERF_COUNT1_*` for `TXCLK`, `MST_R_CLK`, `MST_C_CLK`, `SLV_R_CLK`, `SLV_S_C_CLK`, `SLV_NS_C_CLK`, and event port selectors.  
  - `smnPCIE_RX_NUM_NAK`, `smnPCIE_RX_NUM_NAK_GENERATED`: receive-side NAK statistics.  
  - Include guard `_nbio_7_0_SMN_HEADER`.
- **Dependencies:** Only preprocessor/C header mechanics are visible. The file depends on external register-access code elsewhere to make these constants meaningful.
- **Integration role:** This is binary-interface-facing data for hardware programming. Other driver code can include this header to issue reads/writes against exact SMN addresses without embedding literals, which is important for maintainability and ASIC-family separation.
- **Risks:**  
  - Several symbols alias the same addresses: `smnPCIE_PERF_CNTL_TXCLK3`/`COUNT0_TXCLK3`/`COUNT1_TXCLK3` reuse `0x1118021c/20/24`, which are also used by `MST_C_CLK`; `TXCLK4` reuses `0x11180228/2c/30`, also used by `SLV_R_CLK`. That may be intentional naming for alternate mux views, but from this file alone it is ambiguous and worth verifying before using or refactoring.  
  - Because everything is hardcoded numeric register state, a wrong constant silently becomes a hardware access bug.  
  - Formatting is slightly inconsistent around the `TXCLK3/TXCLK4` block, which raises copy/paste-review concerns.
- **Study notes:**  
  - Read this as a register namespace, not an API. Grouping is semantic: control register, then counter-control/count pairs, then event selectors, then error/NAK stats.  
  - The `smn` prefix matters: these are SMN addresses, not generic software IDs.  
  - If tracing performance-counter setup, start from `smnPCIE_PERF_COUNT_CNTL`, then the per-source `CNTL_*` and paired `COUNT0/COUNT1_*` registers.
