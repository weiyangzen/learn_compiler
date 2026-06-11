# Research: sources/bpf-next/drivers/iio/trigger/Kconfig

Source group: `group-001963-f18c9b00a2b0`
Grouped report: `Docs/researches/groups/group-001963-f18c9b00a2b0_research.md`

## `sources/bpf-next/drivers/iio/trigger/Kconfig`
- **Purpose:** Kconfig menu for standalone IIO trigger drivers.
- **Key symbols/config:** `IIO_HRTIMER_TRIGGER`, `IIO_INTERRUPT_TRIGGER`, `IIO_STM32_LPTIMER_TRIGGER`, `IIO_STM32_TIMER_TRIGGER`, `IIO_TIGHTLOOP_TRIGGER`, `IIO_SYSFS_TRIGGER`.
- **Dependencies:** Most rely on `IIO_SW_TRIGGER` or platform-specific MFD symbols; `IIO_SYSFS_TRIGGER` selects `IRQ_WORK`.
- **Integration role:** Lets the kernel build optional generic or SoC-specific trigger sources consumable by IIO devices.
- **Risks / study notes:** The menu mixes software-only and hardware-backed triggers, so dependency shape matters when trimming kernel size or minimizing trigger surfaces.
