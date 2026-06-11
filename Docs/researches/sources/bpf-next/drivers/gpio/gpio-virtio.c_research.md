# Research: sources/bpf-next/drivers/gpio/gpio-virtio.c

Source group: `group-001315-2ab8f0263533`
Grouped report: `Docs/researches/groups/group-001315-2ab8f0263533_research.md`

## `sources/bpf-next/drivers/gpio/gpio-virtio.c`
- Purpose: VirtIO GPIO controller driver implementing GPIO line access and optional IRQ delivery over virtqueues.
- Important symbols/config: `struct virtio_gpio` owns request/event virtqueues; `_virtio_gpio_req()` serializes per-line requests with preallocated DMA-safe request/response buffers; IRQ support is gated by `VIRTIO_GPIO_F_IRQ`.
- Dependencies: virtio core, `uapi/linux/virtio_gpio.h`, gpiolib IRQ helpers, completions, per-line mutexes, and host-provided config fields `ngpio` and `gpio_names_size`.
- Integration role: probe reads device config, allocates line state, optionally installs a `gpio_irq_chip`, allocates VQs, marks device ready, fetches names, then registers a gpiochip.
- Risks/study notes: request path waits unconditionally for completion with no timeout; IRQ queuing relies on careful `queued/masked/disabled/update_pending/queue_pending` state transitions; `virtio_gpio_direction_output()` sets value before switching direction; name parsing trusts a host-provided string block and only guards overrun after advancing.
