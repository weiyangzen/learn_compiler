# Research: sources/bpf-next/drivers/media/rc/gpio-ir-recv.c

Source group: `group-002229-86663a9ba239`
Grouped report: `Docs/researches/groups/group-002229-86663a9ba239_research.md`

## `sources/bpf-next/drivers/media/rc/gpio-ir-recv.c`
- Purpose: generic GPIO-based raw IR receiver platform driver.
- Important symbols: `struct gpio_rc_dev`, edge IRQ handler, runtime PM/autosuspend support, and OF binding match `"gpio-ir-receiver"`.
- Dependencies: GPIO descriptors, IRQs, rc-core raw APIs, OF properties, runtime PM, and CPU latency QoS.
- Integration role: turns GPIO level changes into `ir_raw_event_store_edge()` samples for software decoding.
- Risks: interrupt latency is critical, hence the runtime-PM/QoS handling; wakeup and autosuspend behavior depend on DT properties and correct PM callbacks.
- Study notes: `linux,rc-map-name` and `linux,autosuspend-period` are the key configuration knobs visible here; map defaults to `RC_MAP_EMPTY`.
