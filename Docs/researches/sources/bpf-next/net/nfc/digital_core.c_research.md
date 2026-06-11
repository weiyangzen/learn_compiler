# Research: sources/bpf-next/net/nfc/digital_core.c

Source group: `group-004118-95e2571b4dd5`
Grouped report: `Docs/researches/groups/group-004118-95e2571b4dd5_research.md`

## `sources/bpf-next/net/nfc/digital_core.c`
Implements the generic execution engine for the NFC digital stack: command queuing/completion, polling scheduler, CRC utilities, protocol selection on target discovery, and the `struct nfc_ops` adapter exposed to the NFC core. It is the orchestration layer beneath technology-specific and DEP-specific logic.

Key symbols: `struct digital_cmd`, command workqueues (`cmd_work`, `cmd_complete_work`), `digital_send_cmd()`, `digital_wq_cmd()`, `digital_wq_cmd_complete()`, polling helpers (`digital_poll_next_tech()`, `digital_wq_poll()`, `digital_start_poll()`), and exported device wrappers `nfc_digital_allocate/register/unregister/free_device()`. Protocol-to-framing/CRC mapping happens in `digital_target_found()`.

Dependencies/integration: depends on `digital.h`, driver ops in `struct nfc_digital_ops`, and the NFC core’s `nfc_allocate_device()` / `nfc_targets_found()` / `nfc_unregister_device()`. It routes technology-specific callbacks into `digital_technology.c` and DEP-specific callbacks into `digital_dep.c`.

Risks/study notes: command queue entries are heap-owned and completion happens asynchronously, so cleanup paths on send failure or unregister deserve close reading. Polling and active-target state are separate; `curr_protocol`, `poll_tech_count`, saved skb state, and callback-owned skbs together form the critical correctness surface.
