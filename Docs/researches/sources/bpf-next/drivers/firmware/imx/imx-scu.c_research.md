# Research: sources/bpf-next/drivers/firmware/imx/imx-scu.c

Source group: `group-001297-659215880a9a`
Grouped report: `Docs/researches/groups/group-001297-659215880a9a_research.md`

## `sources/bpf-next/drivers/firmware/imx/imx-scu.c`
Purpose: core mailbox-based SCU IPC/RPC transport. Important symbols are channel and IPC structs, SCU firmware error-to-Linux mapping, global handle getter `imx_scu_get_handle()`, RX/TX mailbox callbacks, `imx_scu_ipc_write()`, and exported `imx_scu_call_rpc()`. Dependencies: mailbox framework, OF discovery, mutex/completion synchronization, and child platform population. Integration role: foundational transport for all SCU helper services and subdevices. Risks/study notes: response words are stored directly back into caller-provided message buffers; fast-IPC mode changes message framing significantly; timeout is fixed at 3 seconds.
