# Research: sources/bpf-next/sound/soc/sof/sof-client-ipc-kernel-injector.c

Source group: `group-004392-81467673ade5`
Grouped report: `Docs/researches/groups/group-004392-81467673ade5_research.md`

## `sources/bpf-next/sound/soc/sof/sof-client-ipc-kernel-injector.c`
- Purpose: auxiliary debug tool for injecting a raw inbound IPC message into the kernel-side SOF client path.
- Important symbols/configuration: debugfs file `kernel_ipc_msg_inject`; write path copies raw bytes into `kernel_buffer`, resumes/boots DSP, then calls `sof_client_ipc_rx_message()`.
- Dependencies/integration: SOF client auxiliary framework, runtime PM, and max-payload sizing from `sof_client_get_ipc_max_payload_size()`.
- Risks: this bypasses normal transport validation and can intentionally drive unusual RX-side code paths; there is no result readback.
- Study notes: this is a fault-injection and test harness, not production control logic.
