# Research: sources/bpf-next/drivers/net/ethernet/emulex/benet/be_cmds.h

Source group: `group-002446-2f3d1f0be5b7`
Grouped report: `Docs/researches/groups/group-002446-2f3d1f0be5b7_research.md`

## `sources/bpf-next/drivers/net/ethernet/emulex/benet/be_cmds.h`

- Purpose: defines the benet firmware command ABI: WRB/completion formats, opcodes, status codes, async event layouts, queue/object command structs, flash image metadata, resource/profile descriptors, and public command prototypes.
- Important symbols/configuration:
  - Core transport ABI: `struct be_mcc_wrb`, `struct be_mcc_compl`, `struct be_mcc_mailbox`, `MCC_WRB_*`, `CQE_FLAGS_*`, `base_status()`, `addl_status()`.
  - Opcode/subsystem namespace: `CMD_SUBSYSTEM_*`, `OPCODE_COMMON_*`, `OPCODE_ETH_*`, `OPCODE_LOWLEVEL_*`.
  - Async event ABI: `ASYNC_EVENT_CODE_*`, `ASYNC_EVENT_TYPE_*`, `struct be_async_event_*`, PHY misconfig state macros.
  - Request/response header ABI: `struct be_cmd_req_hdr`, `struct be_cmd_resp_hdr`.
  - Pseudo-`amap_*` structs model firmware bitfields byte-by-byte so driver code can use `AMAP_SET_BITS/GET_BITS`.
  - Large command families are represented explicitly: queue creation, stats, flashrom/object read-write, WOL, loopback, PHY info, HSW config, ext FAT logging, function/resource/profile descriptors.
- Dependencies:
  - Relies on kernel integer/endianness/network types and driver types declared elsewhere (`struct be_adapter`, `struct be_resources`, `struct be_vf_cfg`).
  - Hardware-facing layout correctness depends on `__packed`, fixed field sizes, and exact constant values; this header is effectively the driver/firmware contract.
- Integration role:
  - Central shared ABI layer used by `be_cmds.c`, `be_ethtool.c`, and likely queue/rx/tx setup code elsewhere.
  - Also exposes capability and descriptor constants used for policy decisions, not just marshaling.
- Risks:
  - Any field-size or packing mistake breaks firmware communication silently.
  - Several structs intentionally overlap request/response payload sizing; callers must allocate the exact expected DMA buffer sizes.
  - Legacy and newer firmware generations reuse names with versioned semantics; command-version selection in `.c` must match these layouts.
- Study notes:
  - Treat this as protocol documentation first, C header second.
  - The `amap_*` definitions explain many otherwise opaque bit manipulations in `be_cmds.c`.
  - The flash/resource descriptor portions are especially important for binary-tooling and firmware update analysis.
