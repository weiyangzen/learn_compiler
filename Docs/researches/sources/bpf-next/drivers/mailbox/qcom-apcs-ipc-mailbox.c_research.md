# Research: sources/bpf-next/drivers/mailbox/qcom-apcs-ipc-mailbox.c

Source group: `group-002072-dfba54666b07`
Grouped report: `Docs/researches/groups/group-002072-dfba54666b07_research.md`

## `sources/bpf-next/drivers/mailbox/qcom-apcs-ipc-mailbox.c`
- Purpose: Qualcomm APCS IPC mailbox controller exposing 32 one-bit trigger channels backed by a single APCS register write.
- Important symbols/config: `qcom_apcs_ipc_data` supplies the register offset and optional companion clock-controller child name per compatible; each channel’s `con_priv` is just its bit index.
- Core flow: `send_data` ignores caller payload and writes `BIT(idx)` to the selected APCS IPC register via regmap; there is no RX path, startup, shutdown, or TX completion handling.
- Dependencies/integration: probe ioremaps the APCS block into a regmap, registers the mailbox controller, and optionally instantiates a child platform clock controller below `"clock-controller"` using `platform_device_register_full()`.
- Risks/study notes: this is pure signal generation, so clients must treat channels as fire-and-forget; channel namespace is fixed at 32 bits regardless of SoC; remove only unregisters the optional clock device.
