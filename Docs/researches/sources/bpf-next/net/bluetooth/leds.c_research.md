# Research: sources/bpf-next/net/bluetooth/leds.c

Source group: `group-004035-dad1ff0bc148`
Grouped report: `Docs/researches/groups/group-004035-dad1ff0bc148_research.md`

## `sources/bpf-next/net/bluetooth/leds.c`
Purpose: integrates Bluetooth HCI device state with the kernel LED trigger subsystem, providing per-device power LEDs and a global `"bluetooth-power"` trigger.

Important symbols/configuration: `DEFINE_LED_TRIGGER(bt_power_led_trigger)` defines the global trigger; `struct hci_basic_led_trigger` wraps a `led_trigger` plus owning `hci_dev`; `hci_leds_update_powered()` updates both the per-device `hdev->power_led` and the global trigger, keeping the global LED on if any HCI device remains `HCI_UP`; `led_allocate_basic()` allocates and registers a device-managed trigger named `"<hdev->name>-power"`; `hci_leds_init()`, `bt_leds_init()`, and `bt_leds_cleanup()` are the entry points.

Dependencies: Bluetooth HCI core (`struct hci_dev`, `hci_dev_list`, `HCI_UP`, `hci_dev_list_lock`) and LED subsystem APIs (`led_trigger_event`, `led_set_brightness`, `devm_kzalloc`, `devm_kasprintf`, `devm_led_trigger_register`, `led_trigger_register_simple`).

Integration role: HCI code can call `hci_leds_update_powered()` whenever controller power state changes; device initialization attaches a per-controller trigger, while Bluetooth subsystem init/exit manages the global trigger.

Risks: global-state correctness depends on walking `hci_dev_list` under `hci_dev_list_lock`; failed device-managed allocations silently return `NULL`, so callers must tolerate missing LED support; naming and lifetime are tightly coupled to `devm_*` semantics.

Study notes: the per-device trigger is only a thin wrapper around `hci_dev` state, while the global trigger aggregates all controllers; this file is small but is a good example of subsystem-to-LED integration using device-managed resources.
