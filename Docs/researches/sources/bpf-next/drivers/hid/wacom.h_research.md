# Research: sources/bpf-next/drivers/hid/wacom.h

Source group: `group-001872-3576bdbbf8a8`
Grouped report: `Docs/researches/groups/group-001872-3576bdbbf8a8_research.md`

## `sources/bpf-next/drivers/hid/wacom.h`
Purpose: shared Wacom driver header defining core device/container structures, worker types, LED/battery/remote state, and helper declarations used across the Wacom HID driver.

Important symbols/configuration: `struct wacom` is the top-level per-device state, embedding `struct wacom_wac`, work items, timer, LED state, battery state, optional remote state, and transport handles. Supporting structs model LEDs (`wacom_led`, `wacom_group_leds`), batteries, and remotes. Inline helpers include `wacom_schedule_work()`, `wacom_s32tou()`, and `wacom_rescale()`.

Dependencies/integration: Pulls in HID, USB input, LEDs, power supply, kfifo, timers, and a not-shown `wacom_wac` definition from companion headers. This header is the central interface between system code (`wacom_sys.c`) and Wacom protocol logic elsewhere.

Risks: `struct wacom` is large and cross-cutting; many subsystems share it, so lifetime and locking mistakes can cascade. `wacom_s32tou()` intentionally bypasses normal signed HID interpretation, which is necessary for some broken descriptors but easy to misuse. The header exposes many externs, so compile-time coupling is high.

Study notes: Read this before `wacom_sys.c`; it tells you which concerns exist in the driver at all: pen/touch/pad inputs, remote pairing, LED control, battery reporting, and deferred workers.
