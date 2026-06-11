# Research: sources/bpf-next/drivers/media/cec/platform/cec-gpio/cec-gpio.c

Source group: `group-002099-52ceee007d3e`
Grouped report: `Docs/researches/groups/group-002099-52ceee007d3e_research.md`

## `sources/bpf-next/drivers/media/cec/platform/cec-gpio/cec-gpio.c`
- Purpose: generic GPIO-based CEC adapter driver that delegates CEC protocol timing to the software pin core and optionally reports HPD/5V pin changes.
- Important symbols: `struct cec_gpio`, pin ops `cec_gpio_read/high/low`, IRQ handlers for CEC/HPD/5V, `cec_gpio_pin_ops`, and `probe/remove`.
- Dependencies/integration: uses GPIO descriptors, IRQs, `cec_pin_allocate_adapter`, notifier phandle lookup via `cec_notifier_parse_hdmi_phandle`, and pin event helpers `cec_queue_pin_hpd_event`, `cec_queue_pin_5v_event`, `cec_pin_changed`.
- Risks: open-drain line handling depends on `cec_is_low` software state; HPD/5V timestamps are captured in top halves and consumed in threaded handlers; correctness relies on `cec-pin.c` for timing and arbitration.
- Study notes: if HDMI phandle lookup fails permanently, the driver falls back to exposing `CEC_CAP_PHYS_ADDR`, meaning userspace/core can set PA directly.
