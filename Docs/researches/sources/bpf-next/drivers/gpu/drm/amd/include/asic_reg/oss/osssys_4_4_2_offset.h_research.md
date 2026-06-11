# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/oss/osssys_4_4_2_offset.h

Source group: `group-001520-2ee8645ea3a9`
Grouped report: `Docs/researches/groups/group-001520-2ee8645ea3a9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/oss/osssys_4_4_2_offset.h`

- Purpose: generated register offset header for OSSSYS 4.4.2. It maps symbolic register names to offsets within address block `aid_osssys_osssysdec` at base address `0x4280`.
- Important symbols/configuration:
  - Each register has `regNAME` and `regNAME_BASE_IDX`; every visible `BASE_IDX` is `0`.
  - Layout is structured by function: VMID LUTs at `0x0000..0x001f`, cookies at `0x0020..0x0027`, ring control/addressing around `0x0080+`, status/perf/debug around `0x00c0+`, virtualization/client config around `0x0180+`.
  - Newer-revision symbols visible here include entries such as `regIH_DOORBELL_RETRY_CAM`, `regIH_RETRY_CAM_ACK`, `regIH_GPU_IOV_VIOLATION_LOG2`, `regIH_VMID_LUT_INDEX`, `regIH_MEM_POWER_CTRL2`, `regSEM_MAILBOX_CLEAR`, and `regIH_CLIENT_CFG_DATA2`.
- Dependencies: meant to pair with matching `*_sh_mask.h`/bitfield headers and register access helpers. On its own it only gives addresses, not field encodings.
- Integration role: this is the address map side of the hardware interface. Driver code uses these offsets to select the MMIO register, then applies corresponding field masks/shifts to interpret or program it.
- Risks:
  - This file is for `4_4_2`, while the other provided header is `4_2_0`; cross-version pairing is risky because symbols/offsets can be added, removed, or repurposed.
  - Holes and sentinel markers like `regIH_REGISTER_LAST_PART*` / `regSEM_REGISTER_LAST_PART2` indicate partition boundaries; treating the space as dense would be incorrect.
  - Sparse SEM coverage in this snippet suggests this is only part of the full block map; absent offsets should not be inferred.
  - New registers without corresponding visible mask definitions in the prompt are a red flag for incomplete field coverage if someone tried to use only the provided headers together.
- Study notes:
  - Read this as the companion to a mask header: offset selects the register, mask/shift selects the field.
  - The `base address: 0x4280` comment matters: the macro values are offsets inside that block, not absolute addresses.
  - The file is useful for tracking IP evolution: comparing it against older revision headers would highlight added diagnostics, power, mailbox-clear, and client-config registers, but only the visible additions should be noted here.
