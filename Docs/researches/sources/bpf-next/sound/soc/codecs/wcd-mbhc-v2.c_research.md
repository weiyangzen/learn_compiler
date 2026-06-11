# Research: sources/bpf-next/sound/soc/codecs/wcd-mbhc-v2.c

Source group: `group-004327-427e5031a723`
Grouped report: `Docs/researches/groups/group-004327-427e5031a723_research.md`

## `sources/bpf-next/sound/soc/codecs/wcd-mbhc-v2.c`
Purpose: implements MBHC v2 headset detection, button detection, impedance measurement, and related IRQ/workqueue logic for Qualcomm codecs.

Important symbols/configuration:
- `struct wcd_mbhc` is the runtime core: component/jack/config/callbacks, IRQ descriptors, register field table, work items, mutex, current plug state, impedance values, thresholds, and event flags.
- Register access is abstracted through `wcd_mbhc_write_field()` / `read_field()` using a codec-supplied `fields[]` table.
- `wcd_mbhc_event_notify()` coordinates MBHC current source, pull-up, and micbias behavior with external PA/micbias lifecycle events.
- Plug detection flow is asynchronous:
  - mechanical IRQ -> `mbhc_plug_detect_work`
  - ADC-based correction -> `correct_plug_swch`
  - reporting via `snd_soc_jack_report()`
- Button handling uses press/release IRQs plus delayed work to distinguish long presses.
- ADC helpers (`wcd_measure_adc_once`, `wcd_measure_adc_continuous`) support plug classification, cross-connection detection, and special-headset handling.
- Exported lifecycle/API: `wcd_mbhc_init/deinit`, `start/stop`, `event_notify`, `typec_report_plug/unplug`, `get_impedance`, `get/set_hph_type`, `dt_parse_mbhc_data`.

Dependencies/integration:
- Strongly callback-driven through `struct wcd_mbhc_cb`; the codec driver supplies hardware-specific bias/threshold/clock/pullup/impedance operations.
- Integrates with ALSA jack reporting, threaded IRQs, workqueues, runtime PM, and device-tree thresholds.
- Supports both traditional jack path and Type-C analog mux mode.

Risks:
- Highly stateful concurrency: IRQ handlers, delayed work, normal work, and shared flags all interact under a mutex, but sequencing is subtle.
- Many hardware-timing assumptions are hardcoded (`usleep_range`, `msleep`, jiffies-based windows).
- Plug classification depends on runtime micbias level scaling; threshold bugs can misclassify headset/headphone/lineout.
- Error handling sometimes continues with fallbacks rather than failing fast, which is good for hardware robustness but harder to reason about.

Study notes:
- The callback table is the real hardware abstraction boundary.
- The most important execution path is mechanical detect -> ADC correction -> final `DETECTION_DONE`/button-source programming.
- `force_linein`, `extn_cable_hph_rem`, and `is_hs_recording` are key state flags when reading behavior.
