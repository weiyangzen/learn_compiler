# Research: sources/bpf-next/arch/openrisc/lib/string.S

Source group: `group-000800-815a9778de89`
Grouped report: `Docs/researches/groups/group-000800-815a9778de89_research.md`

## `sources/bpf-next/arch/openrisc/lib/string.S`
- Purpose: exception-table-aware bytewise `__copy_tofrom_user` and `__clear_user`.
- Important symbols: fixup labels `99`, exception table entries mapping faulting load/store sites.
- Dependencies/integration: backs `raw_copy_{to,from}_user` and `clear_user` in `uaccess.h`.
- Risks/study notes: always byte-copies, so correctness is prioritized over performance. Return value is remaining bytes, matching generic kernel contract.
