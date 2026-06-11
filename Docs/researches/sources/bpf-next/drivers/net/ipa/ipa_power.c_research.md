# Research: sources/bpf-next/drivers/net/ipa/ipa_power.c

Source group: `group-002685-3c7c12c5eebb`
Grouped report: `Docs/researches/groups/group-002685-3c7c12c5eebb_research.md`

## `sources/bpf-next/drivers/net/ipa/ipa_power.c`
- Runtime/system PM implementation for IPA clocks and interconnect bandwidth, plus optional register-retention control through AOSS QMP.
- Important symbols: `struct ipa_power` stores core clock, QMP handle, and bulk ICC descriptors; `ipa_power_enable()/disable()` bracket core clock + interconnect state; `ipa_runtime_suspend()/resume()` suspend endpoints/GSI before power-off and restore them after power-on; `ipa_suspend()/resume()` wrap system-suspend around PM-runtime force suspend/resume while masking the IPA IRQ line.
- Risks/study notes: correctness depends on `ipa->setup_complete` gating endpoint/GSI suspend/resume; `ipa_power_retention()` is best-effort and logs QMP send failures only; build-time/runtime config comes from `ipa_power_data` supplied by SoC-specific `ipa_data`.
