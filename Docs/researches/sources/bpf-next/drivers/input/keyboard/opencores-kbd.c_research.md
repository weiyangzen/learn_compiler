# Research: sources/bpf-next/drivers/input/keyboard/opencores-kbd.c

Source group: `group-002019-b4d48174d74e`
Grouped report: `Docs/researches/groups/group-002019-b4d48174d74e_research.md`

## `sources/bpf-next/drivers/input/keyboard/opencores-kbd.c`
- Purpose: minimal platform driver for the OpenCores keyboard controller.
- Important symbols/config: ISR reads one byte from MMIO data port and directly reports `c & 0x7f` as keycode with MSB indicating release; `keycodes[i] = i`, assuming controller scancodes match Linux key codes.
- Dependencies/integration: simple MMIO + IRQ platform device, no matrix helper, no custom configuration.
- Risks/study notes: mapping assumption is unusually strong and only valid if hardware really emits Linux keycode-compatible set; no `MSC_SCAN` reporting, buffering, or error handling for protocol anomalies.
