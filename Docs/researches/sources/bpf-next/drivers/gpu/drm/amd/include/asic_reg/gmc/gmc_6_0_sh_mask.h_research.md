# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_6_0_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_6_0_sh_mask.h`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_6_0_sh_mask.h/chunk-c5619d3bc077-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_6_0_sh_mask.h/chunk-c5619d3bc077-00002-of-00003_research.md` |
| 3 | 524288-685083 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_6_0_sh_mask.h/chunk-c5619d3bc077-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-c5619d3bc077-00001-of-00003`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_6_0_sh_mask.h`

This chunk is the start of an AMDGPU generated-style register field header for the GMC 6.0 memory-controller block. It contains only preprocessor constants: each visible register field is represented as a `..._MASK` and matching `...__SHIFT`, with no functions, types, includes, or executable logic. The file is protected by `GMC_6_0_SH_MASK_H` and carries AMD’s permissive license notice.

Important symbol families visible here include ATC/ATS translation controls and fault/status fields, ATC L1/L2 TLB debug/status fields, VM aperture and VMID/PASID mapping fields, `GMCON_*` power/debug/perf/PGFSM controls, large `MC_ARB_*` arbitration/timing/ECC/BIST controls, `MC_CITF_*` client-interface credits/status/configuration, `MC_HUB_*` read/write request and return controls, `MC_IMP_*` impedance calibration/status, and a large set of `MC_IO_*` PHY/debug/calibration fields. Many fields are repeated across read/write paths, memory-controller channels, clients, or D0/D1 instances.

Dependencies are implicit rather than source-level: this header has no includes and defines no helper macros. Its integration role is to provide bit layout constants for other AMDGPU GMC 6.0 register programming code that reads or writes MMIO registers by applying masks and shifts. The actual register addresses, accessors, sequencing, and hardware policy are not visible in this chunk.

Risks are typical for hardware register definition headers. These constants encode a hardware ABI: an incorrect mask, shift, or field pairing can cause bad MMIO programming, especially around memory arbitration, TLB invalidation, PASID/VMID mapping, power gating, refresh, BIST, ECC, or PHY calibration. Many names are mechanically repetitive, so manual edits are prone to copy/paste mistakes. The constants use `L` suffixes and include high-bit masks such as `0x80000000L`; callers should be type-conscious when combining them with 32-bit register values.

Study notes: read symbols as `<REGISTER>__<FIELD>_MASK` plus `<REGISTER>__<FIELD>__SHIFT`. Full-register fields use `0xffffffffL` with shift zero. Repeated blocks such as `MC_HUB_RDREQ_*`, `MC_HUB_WDP_*`, and `MC_IO_DEBUG_*_D0/D1` are best studied by grouping by hardware client or channel rather than linearly. The provided chunk ends mid-definition at `MC_IO_DEBUG...`, so later fields and the closing include guard are not visible here.

### Chunk 2: `chunk-c5619d3bc077-00002-of-00003`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_6_0_sh_mask.h`

This chunk is a generated-style register bitfield mask/shift header for AMD GMC 6.0 memory-controller hardware. It contains only C preprocessor `#define`s, mostly paired as `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`, used to extract or compose fields in 32-bit MMIO register values.

Important symbol groups visible here include `MC_IO_DEBUG_*` debug/calibration fields for DQB, EDC, WCDR, WCK, and many `MC_IO_DEBUG_UP_N` indexed debug registers, almost all using four 8-bit `VALUE0..VALUE3` lanes at shifts `0`, `8`, `16`, and `24`. Later groups cover memory PHY and pad controls such as `MC_IO_DPHY_STR_CNTL_*`, `MC_IO_PAD_CNTL*`, RX/TX PHY controls, memory clock power management via `MCLK_PWRMGT_CNTL`, memory power and timing via `MC_PHY_TIMING*`, `MC_PMG_*`, read arbitration and routing via `MC_RD_*` and `MC_RPB_*`, and sequencer controls/status via `MC_SEQ_*`.

There are no functions, types, includes, or executable logic in the visible chunk. Its integration role is as a low-level hardware ABI map: driver code can include this header and combine these masks/shifts with register addresses from companion register definition headers to program memory controller behavior, debug paths, training, timing, power management, arbitration, and performance counters.

Notable patterns: most registers are 32-bit wide; fields are expressed as `L` suffixed hex constants; many D0/D1 variants duplicate layout for two data/channel instances; several LP and non-LP timing macros share identical field names and masks; some command registers split address bits across `ADR`, `ADR_MSB0`, and `ADR_MSB1`; read-client and RPB fields encode queue selection, switch counts, write-combine behavior, and perf counter selection.

Risks are mainly ABI and maintenance risks. A single incorrect mask or shift can silently misprogram hardware. High-bit constants such as `0x80000000L` need care in signed/unsigned expressions, especially if callers do arithmetic rather than pure bitwise operations. The chunk starts and ends mid-file, including a truncated leading token and a truncated final macro, so completeness cannot be assessed from this view. Because the file is repetitive and likely generated, manual edits are especially error-prone; changes should be validated against the hardware register source/spec and preferably regenerated.

Study notes: treat this header as data, not behavior. To understand runtime effects, search for these macro names in GMC 6.0 driver code and inspect how callers read-modify-write registers. Focus on the register family being touched: `MC_SEQ_*` for DRAM sequencing/training/timing, `MC_PMG_*` for memory power management, `MC_IO_*` for PHY/pad/debug controls, and `MC_RPB/MC_RD_*` for memory-client arbitration.

### Chunk 3: `chunk-c5619d3bc077-00003-of-00003`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_6_0_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header for the GMC 6.0 block. It defines `_MASK` and `__SHIFT` constants used by C driver code to pack, unpack, set, clear, and test hardware register fields without hard-coded bit arithmetic at call sites. The visible content is preprocessor-only: no functions, structs, or executable logic.

Important symbol groups visible here:

- `MC_SEQ_*`: memory-controller sequencer training, wakeup, timing, write-control, TSM debug, TX framing, EDC/DBI/WCDR/FCK fields.
- `MC_SHARED_*`: channel mapping/remapping and blackout control fields.
- `MC_TRAIN_*`: training status and PRBS error fields for DQ, DBI, EDC, WCK, address/control signals.
- `MC_VM_*` and `VM_*`: GPU virtual-memory aperture, page-table, context, TLB, L2 cache, invalidate, fault reporting, and PRT fields.
- `MC_WR_*`: write-client arbitration/throttling groups for CB, DB, hub, TC, graphics, system, and other clients.
- `MC_XBAR_*`: memory crossbar arbitration, channel remap, credits, remote routing, performance monitor, and spare/debug fields.
- `MC_XPB_*`: XPB routing, peer/P2P BAR setup, cache-line grouping config, flush mapping, pipe/interface status, clock gating, sub-block reset/stall controls.
- `MPLL_*`: memory PLL control, status, spread-spectrum, lock/reset timing, microcode instruction fields, and per-DQ PLL power/reset/status fields.

Dependencies are implicit: this header is intended to be included by AMDGPU/DRM source that also knows the corresponding register addresses, likely from a paired register-offset header. These macros only describe bit layout; they do not perform MMIO access or define register addresses in the visible chunk.

Integration role: callers combine these constants with read/modify/write helpers, for example by masking a register value with `FOO__BAR_MASK` and shifting by `FOO__BAR__SHIFT`. The naming convention encodes `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`, which is important for automated use by AMD register helper macros.

Risks and pitfalls:

- This is hardware ABI surface: changing any mask or shift can silently corrupt register programming.
- The chunk begins mid-definition (`AKEUP_MASK...`), so the first visible line is incomplete context and should not be treated as a valid standalone symbol name.
- Many fields repeat across instances, such as `D0`/`D1`, VM contexts, XPB BARs, and route maps. Copy/paste edits are high risk because nearby constants differ only by small suffixes.
- Several masks cover full 32-bit values (`0xffffffffL`), while others use high bits such as `0x80000000L`; consumers should use unsigned-width-safe operations.
- Some field names include reserved/spare/debug/test controls. Driver code should avoid modifying those unless the relevant programming sequence requires it.

Study notes: read this file as register metadata, not business logic. The useful learning path is to pair these masks with the driver code that writes GMC 6.0 registers, then trace how VM setup, memory training, PLL programming, and XPB/P2P routing use these constants during GPU initialization, suspend/resume, fault handling, and memory-management operations.
