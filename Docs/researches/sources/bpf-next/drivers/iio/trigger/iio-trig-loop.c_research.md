# Research: sources/bpf-next/drivers/iio/trigger/iio-trig-loop.c

Source group: `group-001963-f18c9b00a2b0`
Grouped report: `Docs/researches/groups/group-001963-f18c9b00a2b0_research.md`

## `sources/bpf-next/drivers/iio/trigger/iio-trig-loop.c`
- **Purpose:** Experimental software trigger that polls consumers in a tight kernel thread loop.
- **Key symbols:** `iio_loop_thread()` repeatedly calls `iio_trigger_poll_nested()` until stop; `iio_loop_trigger_set_state()` starts/stops the kthread.
- **Dependencies:** kthread/freezer APIs, IIO sw-trigger framework.
- **Integration role:** Provides a “sample as fast as possible” trigger for devices that can tolerate lower-half-only processing.
- **Risks / study notes:** The file explicitly warns about CPU cost and incomplete safety around top-half users. There is no throttling other than scheduler pressure, so it is intentionally aggressive.
