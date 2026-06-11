# Research: sources/bpf-next/arch/openrisc/include/asm/uaccess.h

Source group: `group-000800-815a9778de89`
Grouped report: `Docs/researches/groups/group-000800-815a9778de89_research.md`

## `sources/bpf-next/arch/openrisc/include/asm/uaccess.h`
- Purpose: user-memory access primitives, inline asm fault fixups, bulk copy/clear API.
- Important symbols: `get_user`/`put_user`, `__get_user_asm*`, `__put_user_asm*`, `raw_copy_{to,from}_user`, `clear_user`.
- Dependencies/integration: relies on exception tables, `access_ok`, OpenRISC load/store mnemonics, and assembly helpers in `lib/string.S`.
- Risks/study notes: extremely ABI-sensitive; 64-bit transfers are synthesized as two 32-bit ops; comments still mention PowerPC/shared address-space history; inline asm omits memory clobbers intentionally.
