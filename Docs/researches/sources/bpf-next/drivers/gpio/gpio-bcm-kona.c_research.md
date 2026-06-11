# Research: sources/bpf-next/drivers/gpio/gpio-bcm-kona.c

Source group: `group-001308-4b71f093de15`
Grouped report: `Docs/researches/groups/group-001308-4b71f093de15_research.md`

## `sources/bpf-next/drivers/gpio/gpio-bcm-kona.c`
- Purpose: Broadcom Kona GPIO driver with banked MMIO registers, per-pin lock/unlock hardware protection, debounce, and IRQ domain support.
- Important symbols/config: `struct bcm_kona_gpio_bank` tracks a per-pin unlock reference count because GPIO and IRQ users can independently require the same hardware pin to be unlocked; GPIO control is per-pin via `GPIO_CONTROL(gpio)`, while data/interrupt registers are per-bank; IRQs are mapped through a linear domain and serviced by one chained parent IRQ per bank.
- Dependencies/integration/risk/study notes: depends on OF compatible `"brcm,kona-gpio"` and a platform IRQ per bank; the lock/unlock reference-counting is the core integration nuance, because GPIO requests, IRQ requests, and bank reset all interact with protected hardware state.
