# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/hdp/hdp_4_0_sh_mask.h

Source group: `group-001484-36eef45ccb72`
Grouped report: `Docs/researches/groups/group-001484-36eef45ccb72_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/hdp/hdp_4_0_sh_mask.h`
- Purpose: bitfield map for HDP 4.0 registers, defining `__SHIFT` and `__MASK` constants for packing/unpacking register values.
- Important symbols: cache/path control in `HDP_HOST_PATH_CNTL` and `HDP_MISC_CNTL`; memory and snoop policy in `HDP_MMHUB_CNTL`; low-level MEMIO transaction fields in `HDP_MEMIO_*`; XDP flush/BAR/P2P mailbox encodings; violation/error reporting via `HDP_XDP_GPU_IOV_VIOLATION_LOG` and `HDP_XDP_MMHUB_ERROR`.
- Dependencies: depends on the register names from `hdp_4_0_offset.h`; practical use requires standard kernel-style bitfield composition during MMIO writes.
- Integration role: this is the ABI-like contract for driver code that tunes HDP cache policy, power, XDP bridge behavior, and peer-to-peer address windows.
- Risks: field widths matter. Examples: `HDP_MMHUB_TLVL` uses 3-bit masks, `VFID` in `HDP_XDP_GPU_IOV_VIOLATION_LOG` is 4 bits, and many full-width `RESERVED` masks exist. Porting logic from later versions can corrupt fields because later masks differ.
- Study notes: this version has `HDP_READ_CACHE_INVALIDATE`, `HDP_DEBUG0`, `WRITE_THROUGH_CACHE_DIS`, `LIN_RD_CACHE_DIS`, adaptive/variable cacheline controls, and older `HDP_MEM_POWER_LS` semantics rather than the later `MEM_POWER_CTRL` layout.
