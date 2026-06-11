# Research: sources/bpf-next/include/dt-bindings/mailbox/tegra186-hsp.h

Source group: `group-003732-b23acd1ddc48`
Grouped report: `Docs/researches/groups/group-003732-b23acd1ddc48_research.md`

## `sources/bpf-next/include/dt-bindings/mailbox/tegra186-hsp.h`
Purpose: Tegra HSP mailbox binding helpers. It defines mailbox type selectors, a `SM_128BIT` feature flag, doorbell master bits, shared-mailbox direction flags, and `TEGRA_HSP_SM_RX/TX()` packing helpers. No includes. Risks/study notes: the RX/TX flag lives in bit 31 and the mailbox index is masked to 24 bits, so callers must treat these as packed fields, not plain indices.
