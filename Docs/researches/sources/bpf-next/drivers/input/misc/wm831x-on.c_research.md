# Research: sources/bpf-next/drivers/input/misc/wm831x-on.c

Source group: `group-002024-e0afc5f2fded`
Grouped report: `Docs/researches/groups/group-002024-e0afc5f2fded_research.md`

## `sources/bpf-next/drivers/input/misc/wm831x-on.c`
WM831x ON-pin driver that receives an interrupt on assertion and then polls the ON-pin status register until deassertion, reporting `KEY_POWER` throughout. `struct wm831x_on`, delayed work `wm831x_poll_on()`, and interrupt bridge `wm831x_on_irq()` are the main components; probe converts a platform IRQ through `wm831x_irq()` and registers a non-devm IRQ manually. Dependencies are the WM831x MFD core register/IRQ helpers, workqueues, and input core. Integration role is simple but slightly unusual due to the interrupt-plus-poll model; removal must cancel delayed work and free the IRQ explicitly.
