# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/oss/osssys_7_1_0_offset.h

Source group: `group-001524-86531588720b`
Grouped report: `Docs/researches/groups/group-001524-86531588720b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/oss/osssys_7_1_0_offset.h`

- Purpose: ASIC revision 7.1.0 offset map for the same `osssys_osssysdec` block at base `0x4280`. Structure is the same as 7.0.0: register-offset macros plus `*_BASE_IDX`.
- Important symbols/configuration:
  - Most early IH/ring/perf/flood/status registers keep the same names and offsets as 7.0.0.
  - One visible new register is `regIH_VMID_LUT_INDEX` at `0x0028`, inserted after `regIH_COOKIE_7`.
  - The later register partitions differ materially: `regSEM_REGISTER_LAST_PART2` is `0x011f` here, and the post-semaphore region begins at `regIH_VIRT_RESET_REQ 0x0120`.
  - `regIH_ACTIVE_FCN_ID`, present in the visible 7.0.0 offset map at `0x0180`, is not present here.
- Dependencies: version-specific consumers need a matching 7.1.0 field-mask header or equivalent definitions; reusing 7.0.0 masks may be correct for overlapping registers but that cannot be assumed from this file alone.
- Integration role: this header captures register-layout evolution between ASIC minor revisions while preserving the same broad interrupt-handler programming model: VMID lookup, ring buffers, filtering, VF status, and MMHUB/error plumbing.
- Risks: the changed offsets in the later address range make cross-version mixups particularly dangerous. Code that hardcodes a register name from 7.0.0 or assumes the older partition markers would address different hardware locations on 7.1.0.
- Study notes: compare this file line-by-line with the 7.0.0 offset header before reading driver logic. The stable prefix suggests reuse of common programming sequences, while the changed tail region is the likely source of version-conditionals or feature drift.
