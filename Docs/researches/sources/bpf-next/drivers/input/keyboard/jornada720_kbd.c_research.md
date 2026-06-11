# Research: sources/bpf-next/drivers/input/keyboard/jornada720_kbd.c

Source group: `group-002019-b4d48174d74e`
Grouped report: `Docs/researches/groups/group-002019-b4d48174d74e_research.md`

## `sources/bpf-next/drivers/input/keyboard/jornada720_kbd.c`
- Purpose: IRQ-driven keyboard driver for HP Jornada 710/720/728 using an SSP-attached keyboard controller.
- Important symbols/config: `jornada_std_keymap[128]`; ISR `jornada720_kbd_interrupt()` issues `GETSCANKEYCODE`, reads pending key count, then streams scan bytes and reports `(kbd_data & 0x80)` as release.
- Dependencies/integration: requires platform SSP helpers from `mach/jornada720.h` (`jornada_ssp_start/end/byte/inout`) and a falling-edge IRQ; standard input device with `MSC_SCAN`.
- Risks/study notes: bus timeout handling is only a debug message and flush, with no recovery path; keymap includes zeros and duplicate semantics, so invalid scancodes are silently reported against `0` entries if ever seen.
