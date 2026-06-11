# Research: sources/bpf-next/sound/soc/sof/sof-client.h

Source group: `group-004393-3400a550854f`
Grouped report: `Docs/researches/groups/group-004393-3400a550854f_research.md`

## `sources/bpf-next/sound/soc/sof/sof-client.h`
- Purpose: exported public header for SOF clients, declaring the client device wrapper and helper APIs for IPC, DSP boot, event subscription, and firmware-state access.
- Important symbols/config: `struct sof_client_dev` is just `auxiliary_device + void *data`; convenience macros recover the wrapper from auxiliary/device pointers; inline `sof_client_ipc_tx_message_no_reply()` is the only local implementation detail.
- Dependencies/integration/risks: consumers depend on SOF core to implement these symbols and on ALSA/SOF types such as `snd_sof_widget`, `guid_t`, and `enum sof_fw_state`. Study this header alongside `sof-client.c` to see which helpers are true public contract versus internal conveniences.
