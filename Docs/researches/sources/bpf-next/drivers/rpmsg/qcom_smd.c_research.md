# Research: sources/bpf-next/drivers/rpmsg/qcom_smd.c

Source group: `group-003141-1ec4dada7e24`
Grouped report: `Docs/researches/groups/group-003141-1ec4dada7e24_research.md`

## `sources/bpf-next/drivers/rpmsg/qcom_smd.c`
- Purpose: Qualcomm SMD shared-memory transport, channel discovery, and RPMsg backend in one file.
- Important symbols: `qcom_smd_edge` models one remote processor edge with mailbox/syscon IPC, IRQ, channel list, allocation bitmaps, and scan/state work items. `qcom_smd_channel` models one packet channel with SMEM info blocks, FIFOs, locks, waitqueues, callback state, and endpoint link. `smd_channel_info{,_word}` plus the GET/SET macros abstract byte- vs word-aligned metadata layouts.
- Core logic: `qcom_channel_scan_worker()` walks SMEM allocation tables, filters packet channels for the current edge, and creates channel objects. `qcom_channel_state_worker()` registers/unregisters `rpmsg_device`s as remote state transitions into/out of open. `qcom_smd_channel_intr()` handles state changes, packet framing (`SMD_PACKET_HEADER_LEN`), receive delivery, and `fBLOCKREADINTR` flow signaling. `__qcom_smd_send()` is the blocking/nonblocking transmit path.
- Dependencies/integration: depends on Qualcomm SMEM, mailbox or syscon/regmap IPC, OF-described edges, RPMsg core (`rpmsg_device_ops` and `rpmsg_endpoint_ops`), and child rpmsg devices/control devices. `qcom_smd_register_edge()`/`unregister_edge()` are exported; the platform driver registers every child edge under `compatible = "qcom,smd"`.
- Risks: `qcom_channel_state_worker()` sets `channel->registered = true` after calling `qcom_smd_create_device(channel)` without checking its return, so failed registration can desynchronize internal state. `qcom_smd_probe()` ignores `qcom_smd_register_edge()` failures for individual child nodes. Receive callbacks assume the endpoint callback is valid once channel state is open; that is protected by lock discipline, but it is tightly coupled.
- Study notes: this is both discovery plane and data plane. Read it as three layers: edge setup, channel lifecycle/handshake, and RPMsg endpoint ops.
