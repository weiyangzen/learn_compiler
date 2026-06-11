# Research: sources/bpf-next/arch/mips/include/asm/dec/system.h

Source group: `group-000772-1c7e2ee8a077`
Grouped report: `Docs/researches/groups/group-000772-1c7e2ee8a077_research.md`

## `sources/bpf-next/arch/mips/include/asm/dec/system.h`
- Purpose: declares shared DEC platform globals for slot geometry and TurboChannel presence.
- Important symbols/config: `dec_kn_slot_base`, `dec_kn_slot_size`, `dec_tc_bus`.
- Dependencies/integration/risk: minimal integration glue for board/TC/I/O code. Consumers rely on early platform init to populate these correctly.
