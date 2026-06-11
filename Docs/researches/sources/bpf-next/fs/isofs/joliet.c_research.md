# Research: sources/bpf-next/fs/isofs/joliet.c

Source group: `group-003595-aaee9f6b0350`
Grouped report: `Docs/researches/groups/group-003595-aaee9f6b0350_research.md`

## `sources/bpf-next/fs/isofs/joliet.c`
Purpose: decodes Joliet UCS-2/UTF-16BE names into UTF-8 or a configured NLS charset. Important symbols: `uni16_to_x8()`, `get_joliet_filename()`. Dependencies/integration: uses `ISOFS_SB(...)->s_nls_iocharset`; called from lookup and readdir when Joliet is active. Risks/study notes: strips trailing `;1` and terminal periods to mimic expected Windows/Joliet naming behavior; conversion fallback is `'?'` on unrepresentable characters when using NLS.
