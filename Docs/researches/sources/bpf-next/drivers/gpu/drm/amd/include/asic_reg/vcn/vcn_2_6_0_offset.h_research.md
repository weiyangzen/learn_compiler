# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_2_6_0_offset.h

Source group: `group-001563-c7d3bf3ff7fc`
Grouped report: `Docs/researches/groups/group-001563-c7d3bf3ff7fc_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_2_6_0_offset.h`

- **Purpose:** Pure register-offset definition header for AMD VCN/UVD 2.6.0 hardware. It exposes MMIO register names as `#define` constants, grouped by hardware sub-block, plus paired `_BASE_IDX` macros. The file is data-only: no functions, enums, structs, or includes.
- **Important symbols/configuration:** The header is organized by `addressBlock` comments with a documented block base address, then per-register offsets. Major groups visible here are:
  - `uvd0_ecpudec`: VCPU cache/noncache window setup and indirect access (`regUVD_VCPU_CACHE_OFFSET*`, `regUVD_VCPU_CNTL`, `regUVD_VCPU_IND_INDEX/DATA`).
  - `uvd0_jpegnpdec`, `uvd0_uvd_jpeg_enc_dec`, `uvd0_uvd_jpeg_enc_sclk_dec`, `uvd0_uvd_jpeg_common_*`: JPEG decode/encode control, ring pointers, tiling/address config, interrupts, clock gating, perf counters, soft reset.
  - `uvd0_lmi_adpdec`: Large set of LMI memory-interface registers, especially many `*_64BIT_BAR_LOW/HIGH` pairs for buffer address programming, VMID selection, latency/perf counters, urgent control, and RAS.
  - `uvd0_mmsch_dec`: Multimedia scheduler microcode/SRAM access, interrupts, VF/mailbox state, GPUIOV scheduling registers, scratch registers, VM busy status.
  - `uvd0_uvd_jmi_dec`, `uvd0_uvd_jrbc_*`: JPEG memory interface and JPEG ring-buffer controller registers, including preemption fences and VMID/address windows.
  - `uvd0_uvd_mpcdec`: Motion-prediction cache/search control (`regUVD_MPC_*`).
  - `uvd0_uvd_pg_dec`: Power-gating / dynamic power-gating state, scratch registers, firmware version, address config, RAS status.
  - `uvd0_uvd_rbcdec`: Main ring-buffer controller, semaphores, job start, urgent/swap control.
  - `uvd0_uvddec`: Top-level UVD/VCN status, resets, clock-gating, GPCOM mailboxing, interrupts, ring bases/sizes, context registers, decode surface parameters, scratch space.
- **Dependencies:** No direct code dependencies inside the file. It is intended to be consumed by other driver code that performs register reads/writes and by companion headers that usually provide bitfield masks/shifts. The only visible structural dependency is the include guard `_vcn_2_6_0_OFFSET_HEADER`.
- **Integration role:** This header is part of the hardware/software ABI for the driver. These numeric offsets are the contract used to program firmware mailboxes, queues/rings, MMIO control paths, power management, JPEG engines, and memory apertures. The `addressBlock` base comments and register offsets together appear to define how callers derive concrete register addresses for VCN 2.6.0.
- **Risks:** Version specificity is the main hazard: these constants are tied to VCN 2.6.0, so reuse with another IP revision would silently target wrong registers. The table is large and repetitive, making manual edits error-prone. The file contains offsets only, not field semantics, reset values, or access ordering, so misuse by consumers remains easy. Base addresses are only comments, not checked data, so tooling cannot validate base+offset composition from this header alone.
- **Study notes:** Treat this as a lookup table, not explanatory logic. For understanding behavior, map register groups to runtime flows: top-level control in `uvd0_uvddec`, scheduling in `uvd0_mmsch_dec`, decode submission in `uvd0_uvd_rbcdec`, JPEG-specific paths in `uvd0_jpegnpdec`/`uvd0_uvd_jmi_dec`/`uvd0_uvd_jrbc_*`, and memory aperture programming in `uvd0_lmi_adpdec`. The dense set of `*_64BIT_BAR_*`, `*_VMID`, and ring-pointer registers suggests this header is especially important for queue setup, VM isolation, and firmware-visible buffer mapping.
