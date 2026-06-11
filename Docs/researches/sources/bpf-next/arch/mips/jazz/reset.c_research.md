# Research: sources/bpf-next/arch/mips/jazz/reset.c

Source group: `group-000786-6ece70396f32`
Grouped report: `Docs/researches/groups/group-000786-6ece70396f32_research.md`

## `sources/bpf-next/arch/mips/jazz/reset.c`
- Purpose: hard reset path for Jazz machines via keyboard controller.
- Important symbols: `jazz_write_output`, `jazz_write_command`, `kb_wait`, `jazz_machine_restart`.
- Dependencies/integration: uses `jazz_kh` MMIO state from platform headers and is installed as `_machine_restart` in setup code.
- Risks/study notes: restart loops forever issuing controller reset sequence; timeout only prevents waiting forever on input-buffer-full, not exiting the reset loop.
