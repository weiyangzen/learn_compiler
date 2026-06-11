# Research: sources/bpf-next/drivers/input/keyboard/omap4-keypad.c

Source group: `group-002019-b4d48174d74e`
Grouped report: `Docs/researches/groups/group-002019-b4d48174d74e_research.md`

## `sources/bpf-next/drivers/input/keyboard/omap4-keypad.c`
- Purpose: OMAP4/OMAP5 keypad controller driver with runtime PM and erratum handling for missed key-up events.
- Important symbols/config: revision-aware register access (`reg_offset`, `irqreg_offset`); scan state in `u64 keys`; threaded IRQ reads `FULLCODE31_0/63_32`; runtime suspend callback forces release of stuck keys after hardware auto-idles to mitigate erratum i689.
- Dependencies/integration: DT matrix properties, clock `fck`, runtime PM autosuspend, wake IRQ support, matrix keymap helper, input open/close.
- Risks/study notes: debounce is hardcoded to 16 ms to satisfy erratum; only `rows * 8` bits are iterated in report path because hardware stores 8 columns per row chunk; PM sequencing is central to correctness because IRQ thread resumes the device on demand.
