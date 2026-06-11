## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/hdp/hdp_4_0_offset.h`
- Purpose: register-offset table for the AMD HDP 4.0 `hdp_hdpdec` block at base `0x3c80`; it is pure MMIO metadata, not executable logic.
- Important symbols: `mmHDP_*` macros map register names to word offsets and `*_BASE_IDX` is uniformly `0`. Coverage includes MMHUB tuning (`mmHDP_MMHUB_TLVL`, `mmHDP_MMHUB_CNTL`), host/cache control (`mmHDP_HOST_PATH_CNTL`, `mmHDP_MISC_CNTL`, `mmHDP_READ_CACHE_INVALIDATE`), MEMIO sideband access, XDP direct-to-HDP messaging, P2P BAR programming, and error/violation status (`mmHDP_XDP_GPU_IOV_VIOLATION_LOG`, `mmHDP_XDP_MMHUB_ERROR`).
- Dependencies: meant to be paired with the matching `hdp_4_0_sh_mask.h` bitfield definitions and whatever driver code performs register read/modify/write.
- Integration role: this is the address layer for ASIC-specific HDP programming; other code can stay symbolic and avoid hardcoding offsets.
- Risks: many `RSVD_*` registers are exposed and should not be touched casually; mixing this header with another generation’s mask header would silently target wrong fields; all offsets are version-fixed, so reuse across ASIC families is unsafe.
- Study notes: notable absence of per-surface flag registers found in newer generations; `HDP_MEM_POWER_LS` and single `GPU_IOV_VIOLATION_LOG` indicate an older control layout.

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/hdp/hdp_4_0_sh_mask.h`
- Purpose: bitfield map for HDP 4.0 registers, defining `__SHIFT` and `__MASK` constants for packing/unpacking register values.
- Important symbols: cache/path control in `HDP_HOST_PATH_CNTL` and `HDP_MISC_CNTL`; memory and snoop policy in `HDP_MMHUB_CNTL`; low-level MEMIO transaction fields in `HDP_MEMIO_*`; XDP flush/BAR/P2P mailbox encodings; violation/error reporting via `HDP_XDP_GPU_IOV_VIOLATION_LOG` and `HDP_XDP_MMHUB_ERROR`.
- Dependencies: depends on the register names from `hdp_4_0_offset.h`; practical use requires standard kernel-style bitfield composition during MMIO writes.
- Integration role: this is the ABI-like contract for driver code that tunes HDP cache policy, power, XDP bridge behavior, and peer-to-peer address windows.
- Risks: field widths matter. Examples: `HDP_MMHUB_TLVL` uses 3-bit masks, `VFID` in `HDP_XDP_GPU_IOV_VIOLATION_LOG` is 4 bits, and many full-width `RESERVED` masks exist. Porting logic from later versions can corrupt fields because later masks differ.
- Study notes: this version has `HDP_READ_CACHE_INVALIDATE`, `HDP_DEBUG0`, `WRITE_THROUGH_CACHE_DIS`, `LIN_RD_CACHE_DIS`, adaptive/variable cacheline controls, and older `HDP_MEM_POWER_LS` semantics rather than the later `MEM_POWER_CTRL` layout.

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/hdp/hdp_4_4_2_offset.h`
- Purpose: updated register-offset table for HDP 4.4.2 in address block `aid_hdp_hdpdec`, still based at `0x3c80`.
- Important symbols: prefixes switch to `regHDP_*` instead of `mmHDP_*`. New visible registers include per-surface flag tracking/clear (`regHDP_SURFACE_WRITE_FLAGS`, `regHDP_SURFACE_READ_FLAGS`, and clear variants), `regHDP_MEM_POWER_CTRL`, `regHDP_XDP_GPU_IOV_VIOLATION_LOG2`, and `regHDP_XDP_MMHUB_ERROR` moved to `0x014a`.
- Dependencies: version-matched partner is `hdp_4_4_2_sh_mask.h`; consumers must also tolerate the naming-style change from `mm` to `reg`.
- Integration role: same symbolic MMIO address catalog role as earlier headers, but for a revised HDP layout with expanded diagnostics and power-control granularity.
- Risks: offset reuse from 4.0 is unsafe because register set and positions changed; especially around power control, surface flag registers, and split IOV logging.
- Study notes: `regHDP_READ_CACHE_INVALIDATE` is absent here, while `DEBUG0` remains; the split `GPU_IOV_VIOLATION_LOG`/`LOG2` suggests diagnostic field expansion beyond a single 32-bit register.

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/hdp/hdp_4_4_2_sh_mask.h`
- Purpose: HDP 4.4.2 bitfield definitions for the offsets above.
- Important symbols: new per-surface flags (`HDP_SURFACE_*`), richer `HDP_MISC_CNTL` with atomic-buffer/FED/ECC/early-wrack controls, more detailed `HDP_MEM_POWER_CTRL`, override bits in `HDP_MMHUB_CNTL` and `HDP_XDP_HDP_MC_CFG`, split violation logging via `HDP_XDP_GPU_IOV_VIOLATION_LOG2`, and `HDP_XDP_MMHUB_ERROR` with `*_FED` bits.
- Dependencies: intended to be paired with `hdp_4_4_2_offset.h`; uses the same preprocessor-only convention as other AMD ASIC register headers.
- Integration role: exposes generation-specific policy knobs for cache behavior, memory power gating, virtualization violation reporting, and P2P/XDP routing.
- Risks: several fields changed width/meaning from 4.0. Example: `HDP_MMHUB_TLVL` masks become 4-bit wide, `HDP_XDP_BUSY_STS` expands to `0x00FFFFFF`, `HDP_EDC_CNT` shrinks to one `MEM0_SED_COUNT`, and `GPU_IOV_VIOLATION_LOG` loses `INITIATOR_ID` because it moved into `LOG2`.
- Study notes: this is the clearest sign of a layout evolution rather than a cosmetic rename; code that assumes old monolithic status registers or old cache-control bits would need per-generation handling.

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/hdp/hdp_5_0_0_offset.h`
- Purpose: offset table for HDP 5.0.0, again under `hdp_hdpdec` at base `0x3c80`.
- Important symbols: keeps `mmHDP_*` naming; includes surface flags, `mmHDP_READ_CACHE_INVALIDATE`, `mmHDP_MEM_POWER_CTRL`, split IOV logs (`LOG` and `LOG2`), and the full XDP/P2P register block.
- Dependencies: operationally paired with `hdp_5_0_0_sh_mask.h`; structurally similar to 4.4.2 but with a different symbol prefix convention.
- Integration role: provides the address map for newer HDP programming while preserving enough naming continuity for existing `mmHDP_*`-style consumers.
- Risks: despite the familiar prefix, this is not the same layout as 4.0; some registers reappear (`READ_CACHE_INVALIDATE`) while others follow newer power/IOV structures, so version detection in callers matters.
- Study notes: this header looks like a hybrid evolution: newer surface/power/IOV facilities from 4.4.2 plus some older-style registers retained.

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/hdp/hdp_5_0_0_sh_mask.h`
- Purpose: bitfield definitions for HDP 5.0.0 register programming.
- Important symbols: `HDP_HOST_PATH_CNTL` adds `RD_CPL_BUF_EN`; `HDP_MISC_CNTL` includes old-style flush/cacheline controls plus newer `RAW_ADDR_CAM_ENABLE`, `MMHUB_EARLY_WRACK_ENABLE`, and `ATOMIC_FED_ENABLE`; `HDP_MEM_POWER_CTRL` matches newer split IPH/RC memory control; `HDP_EDC_CNT` expands to four SED counters; `GPU_IOV_VIOLATION_LOG` widens `VFID` to `0x01F00000`.
- Dependencies: must match `hdp_5_0_0_offset.h`; any field-programming helper logic must account for this generation’s exact masks.
- Integration role: encodes generation-specific behavior for cache invalidation, outstanding request limits, memory power gating, P2P mailbox setup, and MMHUB/XDP fault decoding.
- Risks: it is easy to misread this as identical to 4.0 because many names match, but masks do not. `HDP_MMHUB_TLVL` remains 3-bit here, unlike 4.4.2’s 4-bit fields; `VFID`, `EDC_CNT`, and host-path/cache bits also differ.
- Study notes: this file is a good example of why driver code usually needs per-ASIC register headers rather than a shared generic HDP definition.

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/hdp/hdp_5_2_1_offset.h`
- Purpose: offset table for HDP 5.2.1 at base `0x3c80`, using `regHDP_*` naming.
- Important symbols: surface flags, `regHDP_DEBUG0`, `regHDP_MEM_POWER_CTRL`, split `GPU_IOV_VIOLATION_LOG`/`LOG2`, XDP/P2P mailbox and BAR registers, and `regHDP_XDP_MMHUB_ERROR`. Compared with 5.0.0, visible offsets omit `READ_CACHE_INVALIDATE` and `EDC_CNT`.
- Dependencies: the prompt does not include the matching 5.2.1 mask header, so only address-level research is possible here.
- Integration role: another ASIC-specific address catalog for HDP register access, likely selected by generation-specific driver tables.
- Risks: absence of some registers present in nearby versions is itself important; consumers cannot assume contiguous feature support across 5.x. Prefix differences (`regHDP_*` vs `mmHDP_*`) also complicate macro-sharing.
- Study notes: relative to 5.0.0, 5.2.1 appears closer to the 4.4.2 naming style and trimmed register surface, but conclusions about field semantics should wait for the missing companion mask header.
