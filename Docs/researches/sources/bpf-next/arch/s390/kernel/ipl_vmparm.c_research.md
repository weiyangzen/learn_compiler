# Research: sources/bpf-next/arch/s390/kernel/ipl_vmparm.c

Source group: `group-000868-343971c70d63`
Grouped report: `Docs/researches/groups/group-000868-343971c70d63_research.md`

## `sources/bpf-next/arch/s390/kernel/ipl_vmparm.c`
Purpose: helper to extract VM IPL parameter strings from an IPL parameter block and convert them to ASCII with case heuristics.

Important symbols/configuration: exported routine `ipl_block_get_ascii_vmparm`; checks `IPL_PB0_CCW_VM_FLAG_VP` and `vm_parm_len`; detects lowercase directly in EBCDIC byte ranges and otherwise lowercases the full string before `EBCASC()`.

Dependencies: `struct ipl_parameter_block`, EBCDIC conversion macros, `min_t`.

Integration role: used by `ipl.c` for read-only `parm` sysfs output and generic VM parameter display.

Risks: `size - 1` assumes caller passes nonzero `size`; lowercase detection is byte-range based and intentionally simple, so mixed-case interpretation is tied to EBCDIC encoding details.

Study notes: this file is narrowly scoped but explains why VM parm presentation differs from a blind EBCDIC-to-ASCII conversion.
