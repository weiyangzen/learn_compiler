# Research: sources/bpf-next/drivers/iio/trigger/iio-trig-hrtimer.c

Source group: `group-001963-f18c9b00a2b0`
Grouped report: `Docs/researches/groups/group-001963-f18c9b00a2b0_research.md`

## `sources/bpf-next/drivers/iio/trigger/iio-trig-hrtimer.c`
- **Purpose:** Software trigger driven by a periodic high-resolution timer.
- **Key symbols:** `struct iio_hrtimer_info` stores trigger, timer, frequency tuple, and computed period; `sampling_frequency` sysfs attr is parsed with `iio_str_to_fixpoint()`; `iio_hrtimer_trig_handler()` polls the trigger and re-arms the timer.
- **Dependencies:** hrtimer API, IIO trigger and software-trigger frameworks.
- **Integration role:** Creates dynamically instantiated software triggers named by the sw-trigger core, with per-trigger programmable rate.
- **Risks / study notes:** Frequency changes update `info->period` without extra locking; hrtimer callbacks will observe the new value on the next forward. Frequency is stored as `{Hz, uHz}` and parsed in mHz, so unit conversions are compact but easy to misread.
