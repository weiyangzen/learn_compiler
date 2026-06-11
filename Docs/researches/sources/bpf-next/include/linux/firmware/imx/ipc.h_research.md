# Research: sources/bpf-next/include/linux/firmware/imx/ipc.h

Source group: `group-003756-4d8288c50e83`
Grouped report: `Docs/researches/groups/group-003756-4d8288c50e83_research.md`

## `sources/bpf-next/include/linux/firmware/imx/ipc.h`
- Purpose: base RPC message definitions and transport entry points for i.MX System Controller Unit IPC.
- Important symbols: `IMX_SC_RPC_VERSION`, `IMX_SC_RPC_MAX_MSG`, `enum imx_sc_rpc_svc`, `struct imx_sc_rpc_msg`, `imx_scu_call_rpc()`, `imx_scu_get_handle()`.
- Dependencies/integration: foundation for higher-level SCU service APIs in `sci.h` and `svc/*`; config-gated by `CONFIG_IMX_SCU`.
- Risks/study notes: message header is only 4 bytes and intended to prefix fixed-size RPC payloads. Disabled-config stubs use `-ENOTSUPP`.
