# Research: sources/bpf-next/include/linux/input.h

Source group: `group-003765-66debb9ff045`
Grouped report: `Docs/researches/groups/group-003765-66debb9ff045_research.md`

## `sources/bpf-next/include/linux/input.h`
Purpose: primary kernel input subsystem API and object model.  
Important symbols: `struct input_dev`, `input_handler`, `input_handle`, `ff_device`, capability bitmaps, registration/lifecycle APIs, event reporting helpers, polling support, keycode helpers, multitouch/FF integration points, and timestamp handling.  
Dependencies/integration: central header for all input device drivers and handlers; integrates device model, timers, IRQ-safe event delivery, keymaps, force feedback, and multitouch.  
Risks/study notes: locking/context rules are critical and documented inline: some callbacks run under `event_lock` with interrupts off and must not sleep, while open/close/flush use mutex context.
