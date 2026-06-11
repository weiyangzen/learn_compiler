# Research: sources/bpf-next/arch/s390/include/asm/delay.h

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/include/asm/delay.h`
Purpose/role: declares s390 delay primitives and provides macro wrappers `ndelay`, `udelay`, and `mdelay`. The implementations live out of line in `arch/s390/lib/delay.c`.

Integration/study note: this header is intentionally thin; callers get standard Linux delay APIs with s390-specific backend timing.
