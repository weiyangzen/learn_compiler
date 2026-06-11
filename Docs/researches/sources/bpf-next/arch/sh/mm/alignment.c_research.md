# Research: sources/bpf-next/arch/sh/mm/alignment.c

Source group: `group-000883-6d54a3331d84`
Grouped report: `Docs/researches/groups/group-000883-6d54a3331d84_research.md`

## `sources/bpf-next/arch/sh/mm/alignment.c`
- Purpose: tracks unaligned-access statistics and exposes policy/control interfaces.
- Important symbols: counters `se_user/se_sys/...`; policy flags `se_usermode`, `se_kernmode_warn`; `unaligned_user_action()`, `get_unalign_ctl()`, `set_unalign_ctl()`, and `/proc/cpu/alignment` handlers.
- Dependencies/integration: trap code increments counters and consults action policy; task thread flags can override global behavior.
- Risks/study notes: comments define valid/invalid bit combinations, but writes accept raw `'0'..'5'`; procfs error handling leaks created `/proc/cpu` directory if second file creation fails.
