# Research: sources/bpf-next/drivers/reset/reset-tn48m.c

Source group: `group-003140-efd19f78be2b`
Grouped report: `Docs/researches/groups/group-003140-efd19f78be2b_research.md`

## `sources/bpf-next/drivers/reset/reset-tn48m.c`
- Purpose: Delta TN48M CPLD reset controller using a parent regmap and polling for reset completion.
- Key symbols: `tn48m_resets[]` maps reset IDs to bits in `TN48M_RESET_REG`; `tn48m_control_reset()` clears a bit then polls until it becomes set again, suggesting hardware self-clears/reset-complete behavior is inverted from control request.
- Dependencies/integration: regmap is inherited from parent device; only `.reset` and `.status` are exposed, with `status()` returning `1` when bit is clear.
- Risks/study notes: `tn48m_control_reset()` ignores the return value of `regmap_update_bits()` before polling; status semantics are slightly counterintuitive because bit-set means not in reset.
