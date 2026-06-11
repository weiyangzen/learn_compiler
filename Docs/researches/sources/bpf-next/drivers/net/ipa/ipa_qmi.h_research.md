# Research: sources/bpf-next/drivers/net/ipa/ipa_qmi.h

Source group: `group-002685-3c7c12c5eebb`
Grouped report: `Docs/researches/groups/group-002685-3c7c12c5eebb_research.md`

## `sources/bpf-next/drivers/net/ipa/ipa_qmi.h`
- Declares the QMI handshake state container and setup/teardown hooks.
- Important symbols: `struct ipa_qmi` tracks both handles, the modem QRTR socket address, the deferred INIT_DRIVER work item, and readiness flags (`initial_boot`, `uc_ready`, `modem_ready`, `indication_requested`, `indication_sent`).
- Study notes: the comments explain the two-phase boot distinction clearly; `ipa_qmi_setup()` is called only after `ipa_setup()` because it depends on initialized hardware state.
