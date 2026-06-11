# Research: sources/bpf-next/drivers/iio/frequency/Kconfig

Source group: `group-001944-d1a8052126d5`
Grouped report: `Docs/researches/groups/group-001944-d1a8052126d5_research.md`

## `sources/bpf-next/drivers/iio/frequency/Kconfig`
Top-level Kconfig menu for IIO frequency-related devices, covering clock generators/distributors and PLL/DDS-style synthesizers; this subset exposes configs for `AD9523`, `ADF4350`, `ADF4371`, `ADF4377`, `ADMFM2000`, `ADMV1013`, `ADMV1014`, `ADMV4420`, and `ADRF6780`, with dependencies/selects encoding bus, clock, GPIO, or regmap requirements. Its integration role is the feature map for this directory and a quick guide to which drivers expect common clock support versus pure sysfs control.
