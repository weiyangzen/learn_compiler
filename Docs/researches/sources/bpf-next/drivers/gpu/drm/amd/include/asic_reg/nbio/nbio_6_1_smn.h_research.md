# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_smn.h

Source group: `group-001509-2689f328029e`
Grouped report: `Docs/researches/groups/group-001509-2689f328029e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_smn.h`

Purpose: hardware register definition header for AMD NBIO 6.1 SMN space. It exposes fixed MMIO/SMN addresses as C preprocessor macros, likely for low-level DRM/AMDGPU code that programs PCIe/NBIO control and performance counters.

Important symbols/configuration:
- Include guard: `_nbio_6_1_SMN_HEADER`.
- Core control registers:
  - `smnCPM_CONTROL`
  - `smnPCIE_CNTL2`
  - `smnPCIE_CONFIG_CNTL`
  - `smnPCIE_CI_CNTL`
- PCIe performance monitoring block:
  - global control: `smnPCIE_PERF_COUNT_CNTL`
  - per-domain/event controls and counters for `TXCLK`, `MST_R_CLK`, `MST_C_CLK`, `SLV_R_CLK`, `SLV_S_C_CLK`, `SLV_NS_C_CLK`, plus second TX clock bank `TXCLK2`
  - event-port selectors: `smnPCIE_PERF_CNTL_EVENT0_PORT_SEL`, `smnPCIE_PERF_CNTL_EVENT1_PORT_SEL`
- NAK telemetry:
  - `smnPCIE_RX_NUM_NAK`
  - `smnPCIE_RX_NUM_NAK_GENERATED`

Dependencies: standalone macro header with no includes, types, or functions. Its consumers must already know how to read/write SMN registers and how these addresses map into the ASIC access layer.

Integration role: acts as generated or vendor-supplied address metadata for NBIO 6.1-specific driver paths. Other source files would use these constants to implement register programming, performance counter collection, PCIe diagnostics, or link/control tuning without hardcoding raw hex values inline.

Risks:
- No semantic comments or bitfield definitions here, so misuse depends on external knowledge of register layout.
- ASIC-version-specific addresses create portability risk if included from the wrong hardware path.
- Macros are untyped and globally scoped; name collisions or accidental arithmetic misuse are possible.
- Performance counter registers appear in structured sequences; off-by-one or mismatched control/counter pairing is an easy integration error.

Study notes:
- The address layout is clustered: most PCIe perf registers occupy `0x11180200`-`0x1118025c`, which suggests a contiguous monitoring block.
- Naming convention encodes bus function and clock/domain being measured; this is useful for mapping driver counter setup flows.
- This file provides addresses only; understanding actual programming requires the matching bitfield/header definitions or call sites that write these registers.
