# Research: sources/bpf-next/drivers/accessibility/speakup/fakekey.c

Source group: `group-001016-6d8136069d74`
Grouped report: `Docs/researches/groups/group-001016-6d8136069d74_research.md`

## `sources/bpf-next/drivers/accessibility/speakup/fakekey.c`
- Adds a virtual input device so Speakup can inject synthetic keypresses, currently used for a simulated down-arrow.
- Core symbols are `virt_keyboard`, `speakup_add_virtual_keyboard()`, `speakup_remove_virtual_keyboard()`, `speakup_fake_down_arrow()`, and the per-CPU `reporting_keystroke` flag queried by `speakup_fake_key_pressed()`.
- Dependencies are the input subsystem plus low-level preemption/IRQ control. The notable risk is that event injection assumes `virt_keyboard` is valid and serializes with local IRQ/preemption state rather than higher-level input locking.
