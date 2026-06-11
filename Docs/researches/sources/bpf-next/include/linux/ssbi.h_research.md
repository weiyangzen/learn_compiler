# Research: sources/bpf-next/include/linux/ssbi.h

Source group: `group-003815-81e2694e776b`
Grouped report: `Docs/researches/groups/group-003815-81e2694e776b_research.md`

## `sources/bpf-next/include/linux/ssbi.h`
- Purpose / key symbols / deps: SSBI bus accessor declarations with simple regmap-style wrappers. Declares `ssbi_write`, `ssbi_read`, and inline single-byte `ssbi_reg_read`/`ssbi_reg_write`.
- Integration / risks / study notes: the wrappers assume 8-bit register payloads and pass `context` directly as a `struct device *` to lower APIs. Risk is width truncation on write and the loose typing of `context`.
