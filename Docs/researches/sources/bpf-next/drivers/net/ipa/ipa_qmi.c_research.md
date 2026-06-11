# Research: sources/bpf-next/drivers/net/ipa/ipa_qmi.c

Source group: `group-002685-3c7c12c5eebb`
Grouped report: `Docs/researches/groups/group-002685-3c7c12c5eebb_research.md`

## `sources/bpf-next/drivers/net/ipa/ipa_qmi.c`
- Implements the AP/modem QMI handshake that gates modem datapath startup and communicates shared-memory layout plus microcontroller readiness.
- Important symbols: dual handles in `ipa_qmi` are used asymmetrically, with server-side handlers for `INDICATION_REGISTER` and `DRIVER_INIT_COMPLETE`, and a client-side lookup/request flow for `INIT_DRIVER`; `ipa_qmi_ready()` is the central state machine that starts the modem netdev once `modem_ready` and `uc_ready` are both true and any required `INIT_COMPLETE` indication has been sent.
- Risks/study notes: `init_modem_driver_req()` uses a `static` request struct shared across calls/devices and mutates only some fields per boot; stats “size” fields are populated as `ipa->mem_offset + mem->size`, which looks inconsistent with the documented “size” semantics and deserves scrutiny.
