# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/gsp.h

Source group: `group-001750-d5c64ef9a54f`
Grouped report: `Docs/researches/groups/group-001750-d5c64ef9a54f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/gsp.h`
- Purpose: master r535 GSP-RM ABI header covering static info, system info, registry tables, ACPI data, queue formats, suspend metadata, libos args, sequencer commands, WPR metadata, interrupt tables, and RPC message wire structs.
- Important symbols: `GspStaticConfigInfo`, `GspSystemInfo`, `PACKED_REGISTRY_TABLE`, `GspFwWprMeta`, `msgqTxHeader/msgqRxHeader`, `GSP_ARGUMENTS_CACHED`, `LibosMemoryRegionInitArgument`, `GspFwSRMeta`, `RM_RISCV_UCODE_DESC`, `NV2080_CTRL_INTERNAL_INTR_GET_KERNEL_TABLE_PARAMS`, `rpc_message_header_v03_00`, `GSP_MSG_QUEUE_ELEMENT`.
- Dependencies: `nvrm/nvtypes.h`, `engine.h`, `rpc_generic_union` from elsewhere.
- Integration role: nearly every major path in `gsp.c` and `rpc.c` depends on these structs; this is the ABI contract with GSP firmware/RM for boot, RPC transport, queues, suspend, and discovery.
- Risks: this is the highest ABI-risk header in the set; any misalignment, version mismatch, or field drift breaks boot or RPC transport. It also mixes many concerns, making accidental misuse easier.
- Study notes: treat it as the protocol spec for the whole subsystem. Queue layout, registry packing, sequencer opcodes, and WPR/SR metadata are the most operationally important pieces.
