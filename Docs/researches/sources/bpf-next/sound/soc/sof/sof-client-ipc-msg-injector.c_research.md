# Research: sources/bpf-next/sound/soc/sof/sof-client-ipc-msg-injector.c

Source group: `group-004392-81467673ade5`
Grouped report: `Docs/researches/groups/group-004392-81467673ade5_research.md`

## `sources/bpf-next/sound/soc/sof/sof-client-ipc-msg-injector.c`
- Purpose: auxiliary debug tool for injecting outbound IPC requests and reading raw replies.
- Important symbols/configuration: debugfs file `ipc_msg_inject`; IPC3 uses generic raw message buffers; IPC4 uses `struct sof_ipc4_msg` with separate header and payload handling in custom read/write callbacks; send path goes through `sof_client_ipc_tx_message()`.
- Dependencies/integration: runtime PM, SOF client boot helper, IPC type discovery, and max payload sizing from the client framework.
- Risks: userspace must supply ABI-correct raw messages; IPC4 readback only appends payload for `MOD_LARGE_CONFIG_GET`; malformed inputs can stress firmware and host unmarshalling paths.
- Study notes: useful for understanding the practical ABI differences between SOF IPC3 and IPC4 from a tooling perspective.
