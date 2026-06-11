# Research: sources/bpf-next/drivers/net/ipa/ipa_reg.c

Source group: `group-002685-3c7c12c5eebb`
Grouped report: `Docs/researches/groups/group-002685-3c7c12c5eebb_research.md`

## `sources/bpf-next/drivers/net/ipa/ipa_reg.c`
- IPA register lookup and mapping layer: validates register IDs against hardware version, selects the correct register-definition table, and maps the MMIO window.
- Important symbols: `ipa_reg_id_valid()` centralizes per-version register presence checks; `ipa_reg()` wraps `reg(ipa->regs, reg_id)` with validation; `ipa_reg_init()` selects the `ipa_regs_v*` table and ioremaps the `"ipa-reg"` resource.
- Study notes: most other files rely on this layer plus generic `reg_*` helpers for field encoding/offset calculation, so version gating here is foundational.
