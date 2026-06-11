# Research: sources/bpf-next/drivers/gpu/drm/amd/include/ivsrcid/dcn/irqsrcs_dcn_1_0.h

Source group: `group-001573-5025941a3a36`
Grouped report: `Docs/researches/groups/group-001573-5025941a3a36_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/ivsrcid/dcn/irqsrcs_dcn_1_0.h`
- Purpose: exhaustive interrupt source/context ID map for DCN 1.0 display hardware.
- Important symbols/configuration: pairs of `DCN_1_0__SRCID__...` and `DCN_1_0__CTXID__...` macros cover I2C/DDC, HPD/HPD_RX, AUX, OTG timing events, HUBP/DPP/OPTC perf counters, ABM, DMCU/DMCUB mailboxes, power-gating events, flip/flip-away, VM context faults, audio endpoint changes, and many display-pipeline underflow/status events.
- Dependencies/integration: pure macro table, consumed by interrupt-handling code that decodes IV ring entries into higher-level IRQ sources. The comments also encode which status register bank each interrupt belongs to, which can guide ack/mask code generation or manual debugging.
- Risks: extremely dense and mostly untyped. Many events share the same source ID and differ only by context ID, so a handler that ignores `CTXID` will conflate unrelated interrupts. A few comments are malformed or truncated, reinforcing that consumers must trust macro values, not prose.
- Study notes: organize it by subsystem, not file order: DDC/I2C, HPD/AUX, OTG timing, HUBP/DPP/OPTC perf/status, power-domain events, mailbox/audio. Repeated source IDs with different contexts are the key pattern.
