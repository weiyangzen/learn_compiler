# Research: sources/bpf-next/drivers/net/ethernet/freescale/fs_enet/fs_enet.h

Source group: `group-002456-cce96acdc367`
Grouped report: `Docs/researches/groups/group-002456-cce96acdc367_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/fs_enet/fs_enet.h`
Purpose: central shared header for legacy `fs_enet` backends. Important symbols: backend vtable `struct fs_ops`, platform tuning `fs_platform_info`, device private state `fs_enet_private`, FEC register layout for MPC5121 under `CONFIG_FS_ENET_MPC5121_FEC`, packet sizing/alignment constants, and CPM descriptor access macros `CBD*`. Dependencies/integration: included by all `fs_enet` source files; abstracts CPM/FEC differences behind a common NAPI/TX/RX engine. Risks/study notes: `fs_enet_private` overlays backend-specific state in a union, so backend code must respect the correct variant; descriptor macros change implementation based on `CONFIG_CPM1`.
