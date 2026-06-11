# Research: sources/bpf-next/include/linux/extcon/extcon-adc-jack.h

Source group: `group-003755-b76eda84cea8`
Grouped report: `Docs/researches/groups/group-003755-b76eda84cea8_research.md`

## `sources/bpf-next/include/linux/extcon/extcon-adc-jack.h`
Platform-data contract for ADC-based jack detection drivers. `struct adc_jack_cond` maps ADC ranges to extcon IDs, and `struct adc_jack_pdata` packages device name, IIO consumer channel name, supported cable IDs, condition table, IRQ flags, debounce/handling delay, and wakeup capability. Dependencies are extcon core and module basics. Integration is older board/platform-data style drivers translating analog measurements into extcon state. Risk is data-driven correctness: condition ranges must be complete/non-overlapping enough for stable detection, and comments imply a sentinel-terminated condition array.
