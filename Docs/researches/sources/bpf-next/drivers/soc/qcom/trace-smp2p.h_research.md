# Research: sources/bpf-next/drivers/soc/qcom/trace-smp2p.h

Source group: `group-003293-c7db378656bd`
Grouped report: `Docs/researches/groups/group-003293-c7db378656bd_research.md`

## `sources/bpf-next/drivers/soc/qcom/trace-smp2p.h`
Purpose: Tracepoints for Qualcomm SMP2P negotiation, SSR acknowledgement, inbound notifications, and local bit updates.

Important symbols/configuration: `smp2p_ssr_ack`, `smp2p_negotiate`, `smp2p_notify_in`, and `smp2p_update_bits` log device/client names and protocol state. `smp2p_negotiate` prints feature flags with `SMP2P_FEATURE_SSR_ACK`.

Dependencies/integration: Relies on `struct smp2p_entry` and the SMP2P core definitions from the including C file; uses `dev_name()` for stable textual identity.

Risks/study notes: Feature flag printing currently knows only `SMP2P_FEATURE_SSR_ACK`; future flags would need explicit extension or traces will be harder to interpret.
