# Research: sources/bpf-next/include/linux/platform_data/gpio-htc-egpio.h

Source group: `group-003800-aa2db1d5cd44`
Grouped report: `Docs/researches/groups/group-003800-aa2db1d5cd44_research.md`

## `sources/bpf-next/include/linux/platform_data/gpio-htc-egpio.h`
- Platform description for HTC’s simple EGPIO GPIO/IRQ expander.
- Important symbols: `HTC_EGPIO_OUTPUT`, `HTC_EGPIO_INPUT`, `struct htc_egpio_chip` describing a GPIO register range, and `struct htc_egpio_platform_data` describing bus/register widths, IRQ block layout, ACK behavior, and chip descriptors.
- Integration role: board code declares register windows and IRQ/GPIO allocation so the expander driver can instantiate gpiochips and irqchips.
- Risks/study notes: direction and initial values are bitfields sized by `num_gpios`, so register width and chip span must line up exactly. `invert_acks` indicates hardware-level ACK polarity quirks that are easy to get wrong.
