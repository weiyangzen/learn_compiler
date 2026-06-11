# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vpe_6_1_fw_if.h

Source group: `group-001367-c8fa83507eb0`
Grouped report: `Docs/researches/groups/group-001367-c8fa83507eb0_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vpe_6_1_fw_if.h`

- Purpose: firmware-interface header for VPE 6.1 command construction. It defines VPE opcodes, subopcodes, and packed field macros for descriptor, plane-config, config, indirect, and poll commands.
- Important symbols: `enum VPE_CMD_OPCODE`; common header builder `VPE_CMD_HEADER`; command-specific builders like `VPE_DESC_CMD_HEADER`, `VPE_PLANE_CFG_CMD_HEADER`, `VPE_DIR_CFG_CMD_HEADER`, `VPE_IND_CFG_CMD_HEADER`; element-size enum `VPE_PLANE_CFG_ELEMENT_SIZE`; poll helpers `VPE_CMD_POLL_REGMEM_*`.
- Dependencies: pure macro/enum header with no code, but it is firmware-ABI relevant because users of these macros are expected to emit exact dword layouts understood by VPE firmware.
- Integration role: this is the encoding spec that higher-level VPE ring code would use to serialize commands into buffers sent to the VPE engine.
- Risks: field macros are correctness-critical; notably `VPE_PLANE_CFG_CMD_HEADER` uses `npd0` for both destination fields and ignores the `npd1` parameter, which looks like a visible encoding bug or at least a review hotspot. Mask naming is sometimes logical-width-based rather than shifted-mask-based, which invites misuse.
- Study notes: because this file is ABI-facing, review it as packet-format documentation. Cross-check every `_SHIFT`/`_MASK` pair and every builder macro before trusting generated command streams.
