# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_offset.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_offset.h`
Chunk count: 4

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_offset.h/chunk-c33e8e0f2398-00001-of-00004_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_offset.h/chunk-c33e8e0f2398-00002-of-00004_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_offset.h/chunk-c33e8e0f2398-00003-of-00004_research.md` |
| 4 | 786432-819818 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_offset.h/chunk-c33e8e0f2398-00004-of-00004_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-c33e8e0f2398-00001-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_offset.h`

This chunk is the start of a generated-style AMDGPU register offset header for MMHUB 9.4.1. It defines preprocessor constants mapping MMHUB hardware register symbolic names to register offsets, plus paired `_BASE_IDX` constants. The file has only declarations/macros in the visible portion; there are no functions, structs, includes, or executable logic.

Important symbols are grouped by commented hardware address blocks:

- `mmhub_dagb_dagbdec0` through `mmhub_dagb_dagbdec4`, with base addresses `0x68000`, `0x68200`, `0x68400`, `0x68600`, and `0x68800`.
- Each DAGB block repeats a fixed register layout with names such as `mmDAGB*_RDCLI0..15`, `WRCLI0..15`, `RD_CNTL`, `WR_CNTL`, GMI controls, clock-gating controls, virtual-channel controls, FIFO/credit status, pending-status registers, and performance counter registers.
- Visible offsets are contiguous per DAGB instance in `0x80` register steps: `DAGB0` starts at `0x0000`, `DAGB1` at `0x0080`, `DAGB2` at `0x0100`, `DAGB3` at `0x0180`, and `DAGB4` at `0x0200`.
- `mmhub_ea_mmeadec0`, `mmhub_ea_mmeadec1`, and the beginning of `mmhub_ea_mmeadec2` define memory-controller/effective-address decode registers. These include DRAM/GMI/IO client-to-group mappings, group-to-VC mappings, priority/urgency/queueing controls, address normalization ranges, address hashing, chip-select address decode configuration, SDP arbitration/priority/credit controls, EDC counters/mode, DSM controls, and error/status registers.
- Every visible `_BASE_IDX` is `1`, which likely selects the register aperture/base table used by AMDGPU register access macros.

Dependencies are implicit: this header is meant to be consumed by AMDGPU MMHUB/ASIC code and paired with other generated headers, usually mask/shift headers and access helpers. The macros themselves depend only on the C preprocessor. Consumers are expected to combine the symbolic offset with AMDGPU register read/write helpers that understand `_BASE_IDX`.

Its integration role is ABI/binary-tooling-relevant because these constants encode hardware register layout. A wrong offset can make the driver program or inspect the wrong MMIO register, affecting GPU memory routing, arbitration, address decoding, clock gating, error reporting, or performance counters.

Risks in this chunk are mostly data integrity risks rather than algorithmic bugs. The file is repetitive and likely generated, so manual edits are hazardous. Gaps are visible, for example around `DAGB*_WR_MISC_CREDIT` to `DAGB*_WRCLI_GPU_SNOOP_OVERRIDE`, and in MMEA ranges such as `0x032e` to `0x0355`; these may be reserved or omitted registers, not necessarily errors. The provided chunk ends mid-definition at `mmMMEA2_ADDRDEC0_COL_SEL_HI_CS01`, so the file is incomplete here and no conclusion should be drawn about closing guards or later register blocks.

Study notes: treat names as the primary documentation of hardware function. `DAGB` sections describe repeated data/address gateway behavior per instance; `MMEA` sections describe memory/effective-address decode and arbitration behavior per instance. When tracing usage, search for exact macro names or shared prefixes such as `mmDAGB0_RD_CNTL`, `mmMMEA0_ADDRDEC_SELECT`, or `mmMMEA*_ERR_STATUS`, and verify any write sequence against the paired mask/shift definitions rather than relying on offsets alone.

### Chunk 2: `chunk-c33e8e0f2398-00002-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_offset.h`

This chunk is a generated-style AMD MMHUB 9.4.1 register offset header. It exposes C preprocessor constants mapping symbolic MMIO register names to register offsets, plus matching `*_BASE_IDX` constants used to select the register base aperture. The file content shown is data-only: no functions, structs, includes, guards, or bitfield definitions are visible in this chunk.

Important visible register groups:

- `mmMMEA2_*`, `mmMMEA3_*`, `mmMMEA4_*`: memory-management/effective-address decoder blocks. These define DRAM, GMI, IO, SDP, address normalization, address decode, hashing, EDC, DSM, perf counter, and clock-control registers.
- Address block comments document hardware block groupings and base addresses, e.g. `mmhub_ea_mmeadec3` at `0x69900`, `mmhub_ea_mmeadec4` at `0x69e00`.
- `mmPCTL0_*`: power/control and deep-sleep related registers for MMHUB slices and UTCL2, including save/restore ranges and RENG RAM index/data controls.
- `mmVML1_0_*`, `mmVML1PL0_*`, `mmVML1PR0_*`: L1 TLB status and performance counter registers.
- `mmATCL2_0_*`: ATC L2 control/status/cache/power/clock registers.
- `mmVML2PF0_*`, `mmVML2VC0_*`: VM L2 control, protection fault handling, context controls, invalidation engines, and page table base/start/end address registers.
- `mmVMSHAREDPF0_*`, `mmVMSHAREDVC0_*`, `mmVMSHAREDHV0_*`: shared VM, framebuffer aperture, PCI/IOMMU/ATS, virtualization, MARC, and GPUIOV-related registers.
- `mmATCL2PFCNTR0_*`, `mmATCL2PFCNTL0_*`, `mmVML2PL0_*`, `mmVML2PR0_*`: performance counter result/configuration registers.
- `mmDAGB5_*` and start of `mmDAGB6_*`: DAGB read/write client, credit, pending, VC, clock, FIFO, and perf counter registers.

Dependencies are implicit through macro use: this header provides constants for code that performs AMDGPU MMIO register reads/writes or register table construction. The visible chunk itself has no compile-time dependencies except the C preprocessor. Every register has a paired `*_BASE_IDX`, usually `1`; two visible aliases, `mmMC_VM_XGMI_LFB_CNTL` and `mmMC_VM_XGMI_LFB_SIZE`, use `BASE_IDX 0`.

Integration role: this is ABI/binary-tooling-relevant hardware metadata. Driver code can refer to symbolic names instead of raw offsets, while tooling can map hardware register names to offsets for dumps, diagnostics, firmware interaction, or register programming sequences.

Risks and gotchas:

- This chunk begins and ends mid-file; surrounding guards, earlier blocks, and the full `mmDAGB6_*` set are not visible.
- Register offsets are dense and repetitive; manual edits are high risk. A wrong hex value or mismatched `*_BASE_IDX` can target the wrong hardware register.
- Some offset numbers are reused across differently based register spaces. For example, `mmMC_VM_XGMI_LFB_CNTL` is `0x0823` with `BASE_IDX 0`, while nearby `mmMMEA4_ADDRDEC2_ADDR_SEL2_CS01` also uses `0x0823` with `BASE_IDX 1`.
- No bit masks, shifts, reset values, or access permissions are present here, so this file only answers “where is the register,” not “how to program it.”

Study notes: treat the naming pattern as the primary structure. Prefixes identify block instances (`MMEA3`, `PCTL0`, `VML2VC0`, `DAGB5`), suffixes identify register purpose, and `addressBlock` comments give the hardware grouping and base address context. For actual behavior, this offset header must be paired with corresponding mask/shift headers or driver call sites.

### Chunk 3: `chunk-c33e8e0f2398-00003-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_offset.h`

This chunk is a generated-style AMDGPU MMHUB register offset header. It defines preprocessor constants mapping MMHUB 9.4.1 register names to MMIO register offsets, plus paired `_BASE_IDX` constants, which are consistently `1` in the visible region.

Important visible register groups:

- `mmDAGB6_*` and `mmDAGB7_*`: DAGB decoder blocks for read/write client routing, control, GMI control, virtual-channel control, credit state, pending status, FIFO state, perf counters, and reserved slots.
- `mmMMEA5_*`, `mmMMEA6_*`, `mmMMEA7_*`: memory/EA decoder blocks covering DRAM, GMI, and IO arbitration; client-to-group and group-to-VC maps; priority aging/queuing/fixed/urgency controls; address normalization; address decode hash, chip-select, mask/config/select fields; SDP arbitration and perf/EDC/DSM/error registers.
- `mmPCTL1_*`: power/control block offsets for MMHUB deep sleep, slice DAGB busy/DS allow state, UTCL2/slice replay-engine RAM access, and state-control register save ranges/exclusion sets.
- `mmVML1_1_*`, `mmVML1PL1_*`, `mmVML1PR1_*`: L1 TLB status and perf counter register offsets.
- `mmATCL2_1_*`: ATC L2 control, cache data/status, clock/power, DSM, and group real-time class registers.
- `mmVML2PF1_*`: VM L2 page-fault/protection-fault controls, fault address/default address registers, identity aperture registers, bank/parity controls, and clock control.
- `mmVML2VC1_*`: VM context controls, invalidate engine sem/request/ack registers, invalidate address ranges, and context page-table base/start address registers. The chunk ends mid-symbol after `#define mmVML2V`, so this file continues beyond the provided view.

Dependencies are implicit C preprocessor consumers in AMDGPU register access code. These macros carry no logic themselves; their integration role is to provide stable symbolic names for hardware register offsets used by driver code and related generated register-field headers.

Risks and study notes:

- This is ABI/hardware-contract-sensitive data. A wrong offset or `_BASE_IDX` can make the driver read/write the wrong MMIO register.
- The visible offsets are mostly sequential inside address blocks but include intentional gaps, such as between MMEA address decode/global control and IO ranges, and around perf/EDC registers. Do not “fix” gaps without hardware source data.
- Register families repeat across instances (`DAGB6/7`, `MMEA5/6/7`) with offset deltas. That repetition is useful for review, but edits should still treat each define as authoritative.
- The chunk is partial at both boundaries, so include guards, license text, earlier blocks, and later `VML2VC1` definitions are not visible here.

### Chunk 4: `chunk-c33e8e0f2398-00004-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_offset.h`

This chunk is the tail of an AMD GPU MMHUB 9.4.1 register-offset header. It defines preprocessor constants mapping named MMHUB/UTCL2 virtual-memory registers to MMIO register offsets, plus matching `_BASE_IDX` constants. The visible section is entirely declarative: no functions, structs, or executable logic.

Important symbols are grouped by generated `addressBlock` comments. The visible groups cover `mmhub_utcl2_vmsharedpfdec:1`, `vmsharedvcdec:1`, `vmsharedhvdec:1`, ATC L2 perf counter blocks, and VM L2 perf counter blocks. Most registers have `BASE_IDX 1`, indicating they belong to the second base-index/register aperture instance. The register names expose VM aperture setup, framebuffer location, AGP/system aperture limits, HBM/cacheable DRAM ranges, XGMI/GPUIOV controls, IOMMU/ATS controls, per-VF framebuffer size offsets, MARC base/relocation/length registers, and performance counter configuration/result registers.

The chunk starts in the middle of a repeated VML2VC1 VM context table range: context 10-15 page-table start addresses, then context 0-15 page-table end addresses, each split into `LO32`/`HI32` offsets. The first visible line appears truncated or missing its leading `#define`/macro prefix due to chunk boundaries, so this chunk alone should not be treated as syntactically complete.

Dependencies are implicit C preprocessor consumers in the AMD DRM driver stack. These macros are likely included by generated register access code or hardware programming paths that use symbolic offsets with lower-level MMIO read/write helpers. No local includes are visible in this chunk.

Integration role: this file is ABI/binary-tooling-relevant in the hardware sense because the numeric offsets define the contract between driver code and ASIC registers. Any offset change can redirect MMIO accesses to the wrong register. The regular naming pattern also matters for generated tables, diagnostics, and scripts that may derive register families from macro names.

Risks and study notes: treat the constants as generated hardware data, not hand-authored business logic. The main risks are off-by-one offsets in repeated context/VF/perfcounter sequences, stale values relative to silicon documentation, and accidental edits breaking register programming. When studying usage, search for macro names without `_BASE_IDX` first, then trace how the paired base index is combined with MMIO base-address tables.
