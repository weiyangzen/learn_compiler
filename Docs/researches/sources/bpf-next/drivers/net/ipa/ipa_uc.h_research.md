# Research: sources/bpf-next/drivers/net/ipa/ipa_uc.h

Source group: `group-002686-943646f240e1`
Grouped report: `Docs/researches/groups/group-002686-943646f240e1_research.md`

## `sources/bpf-next/drivers/net/ipa/ipa_uc.h`
- Purpose: public API for microcontroller config, interrupt handling, boot-time power proxying, and crash notification.
- Important symbols: `ipa_uc_power()` documentation explains the INIT_COMPLETED handshake and when the proxy PM ref is released.
- Integration: meant to be called by broader IPA init/teardown and panic paths; interrupt handler depends on `enum ipa_irq_id`.
- Study note: no direct command API is exported; only the panic path sends a command from outside `ipa_uc.c`.
