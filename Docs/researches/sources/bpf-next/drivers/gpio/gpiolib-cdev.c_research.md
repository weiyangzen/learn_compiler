# Research: sources/bpf-next/drivers/gpio/gpiolib-cdev.c

Source group: `group-001316-32c25ca494de`
Grouped report: `Docs/researches/groups/group-001316-32c25ca494de_research.md`

## `sources/bpf-next/drivers/gpio/gpiolib-cdev.c`
Purpose: implements the GPIO character-device userspace ABI: chip info, line info, line requests, line value I/O, edge events, reconfiguration, watch notifications, and v1 compatibility.

Important symbols/configuration:
- Static assertions validate UAPI struct alignment and packing for compat safety.
- V1 ABI (`CONFIG_GPIO_CDEV_V1`): `linehandle_*`, `lineevent_*`.
- V2 ABI: `struct linereq`, `struct line`, `linereq_create()`, `linereq_get_values()`, `linereq_set_values()`, `linereq_set_config()`.
- Edge/event machinery: `edge_irq_handler/thread`, `debounce_setup`, `edge_detector_setup/update/stop`, optional HTE path.
- Chip-wide chardev state: `struct gpio_chardev_data`, lineinfo watch/read/poll, notifier callbacks.
- Registration entry points: `gpiolib_cdev_register()`, `gpiolib_cdev_unregister()`.

Dependencies/integration:
- Deeply tied to `struct gpio_desc`, `gpio_device`, gpiolib notifiers, pinctrl availability checks, anon inode/file descriptor helpers, and IRQ/HTE subsystems.
- Exposes UAPI from `<uapi/linux/gpio.h>`; ABI stability matters.
- `gpiod_line_state_notify()` feeds lineinfo watch events.

Risks:
- Large concurrency surface: SRCU for chip lifetime, mutexes for config, spinlocks for FIFOs, notifier/workqueue interactions, hardirq/threaded IRQ handoff.
- Event sequencing differs across single-line vs multi-line requests and HTE vs non-HTE; regressions here are ABI-visible.
- Software debounce and HTE coexistence is subtle, especially sequence-number compensation and discarded-event accounting.
- Multiple cleanup paths rely on `DEFINE_FREE`, notifier unregister order, and `free_irq_label(free_irq(...))` conventions.

Study notes:
- Read by subsystem slice: v2 request lifecycle, event path, lineinfo watch path, then v1 compat.
- The code treats “used” as advisory; actual exclusivity still depends on request success.
- V2 configuration validation is where most ABI policy lives: direction, bias, drive, debounce, edge/event-clock constraints.
