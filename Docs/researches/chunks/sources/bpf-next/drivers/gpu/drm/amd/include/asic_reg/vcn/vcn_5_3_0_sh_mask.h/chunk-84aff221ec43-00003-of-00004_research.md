## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_5_3_0_sh_mask.h`

This chunk is a generated AMD VCN 5.3.0 register bitfield header. It defines `_SHIFT` and `_MASK` constants for manipulating hardware MMIO register fields used by the AMDGPU DRM driver, especially UVD/VCN video decode, encode, JPEG decode, memory interface, clock gating, reset, interrupt, and command-ring blocks.

Important symbol groups visible here:

- `UVD_FW_POWER_STATUS`, `UVD_CNTL`, `UVD_SOFT_RESET`, `UVD_SOFT_RESET2`, `UVD_MMSCH_SOFT_RESET`, `UVD_WIG_CTRL`: firmware power-state, control, reset, scheduler reset, and WIG/AVM reset/clock-force fields.
- `UVD_CGC_STATUS`, `UVD_CGC_UDEC_STATUS`, `UVD_SUVD_CGC_STATUS`: clock-gating status bits for system, decode, encode, MMSCH, AV1/VP9/HEVC/H.264 subblocks, and all-encode/all-decode activity.
- `CDEFE_SUVD_CGC_GATE`, `CDEFE_SUVD_CGC_GATE2`, `CDEFE_SUVD_CGC_CTRL`: SUVD/CDEFE clock-gate enable and mode fields, including AV1, FBC, MPBE, AVM, SIT/SMP/MPC blocks.
- `UVD_VCPU_*`: VCPU cache/non-cache offsets and sizes, VCPU control, trace, indirect index/data access, runstall/reset/debug/JTAG fields.
- `UVD_LMI_*`: extensive local-memory-interface address BAR fields, VMID selection, urgent/QoS/stall controls, coherency, CRC, latency/perfmon counters, swap controls, prefetch, memory credits, and clean-status bits.
- `UVD_JRBC0/1/2/3_*`: repeated JPEG ring-buffer controller definitions for ring write/read pointers, IB size, ring control, timeout timers, status/interrupt bits, preemption command/fence data, buffer status, and scratch registers.
- `UVD_JPEG_*`, `JPEG_DEC_*`: JPEG decode control, ring base/pointers/size, SPS image dimensions and chroma format, decode/tier controls, interrupt enable/status, output buffer pointers, pitch, tiling/surface address configuration for GFX8/GFX10, output XY, GP command/data, and soft reset.
- `UVD_JMI_*`, `JPEG_MEMCHECK_*`: JPEG memory interface controls, urgent/latency/perfmon state, memory clamping/safe address registers, clean status, interrupt enable/status/ack, and read/write high/low memory-check error reporting.

Dependencies are purely preprocessor-level: consumers include this header and combine these constants with register-address headers and AMDGPU register read/write helpers. The constants assume 32-bit register values; most masks use `L` suffix and cover either single-bit flags, packed small fields, or full `0xFFFFFFFFL` data/address halves.

Integration role: this file is part of the ASIC register-description layer. Runtime driver code can write fields by shifting values according to `__SHIFT` and masking with `__MASK`, or test status bits after MMIO reads. The address-block comments show the hardware register namespaces this chunk covers, including decoder, JPEG, JMI, LMI, JRBC, and common interrupt/memcheck blocks.

Risks and caveats:

- This is hardware-contract data, not logic. A wrong mask or shift can cause invalid MMIO programming, broken video/JPEG engines, hangs, bad power/reset sequencing, or memory access faults.
- Many register families are repeated with near-identical layouts across JRBC instances; copy/paste edits are high risk.
- Full-width masks and split 64-bit BAR low/high fields require callers to handle address splitting, alignment, VMID, and endian/swap settings correctly.
- Interrupt/status/ack registers use matching bit layouts; callers must know whether bits are write-one-to-clear or normal write fields from external hardware docs or driver usage, not from this chunk alone.
- The chunk starts and ends mid-file, so header guards, includes, surrounding register groups, and final definitions are not visible.

Study notes: treat this header as generated ABI-like hardware metadata. Read it alongside the corresponding register-address header and the VCN/JPEG driver implementation that uses these names. The most useful way to study it is by grouping fields by subsystem: reset/power, clock gating, VCPU setup, LMI memory routing, JRBC command rings, JPEG decode path, and interrupt/memcheck handling.
