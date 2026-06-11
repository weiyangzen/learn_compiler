# Research: sources/bpf-next/drivers/macintosh/via-pmu.c

Source group: `group-002069-87c7bab9d8de`
Grouped report: `Docs/researches/groups/group-002069-87c7bab9d8de_research.md`

## `sources/bpf-next/drivers/macintosh/via-pmu.c`
Purpose: main PMU driver for PowerBooks/PowerMacs, covering low-level VIA protocol, ADB bridging, power/battery management, suspend/resume, `/proc/pmu`, and `/dev/pmu`.

Important symbols/configuration: large PMU opcode length table `pmu_data_len[256][2]`; protocol state machines `pmu_state` and `int_data_state`; request queues `current_req`, `req_awaiting_reply`; battery globals `pmu_battery_count`, `pmu_batteries[]`, `pmu_power_flags`; IRQ/statistics handling; public APIs `pmu_request()`, `pmu_queue_request()`, `pmu_poll()`, `pmu_wait_complete()`, `pmu_suspend()/resume()`.

Dependencies: VIA MMIO, PMAC feature calls, ADB/CUDA/PMU interfaces, procfs, miscdevice, suspend/syscore infrastructure, backlight and event helper modules, OF discovery on PPC.

Integration role: early platform bring-up via `find_via_pmu()`, request/interrupt engine for PMU commands, translation layer for ADB and CUDA-style operations, battery polling and publication, user-visible control devices, and machine-specific sleep/shutdown/restart flows.

Risks: very large legacy driver with many global mutable states and architecture/model conditionals; protocol timing is hand-managed and sensitive; interrupt buffering uses two small fixed slots; suspend paths rely on machine-specific low-level assumptions; `/dev/pmu` write path is effectively stubbed.

Study notes: KeyLargo systems use an extra GPIO interrupt source; PMU ADB autopoll is implemented by PMU commands rather than direct bus toggling; sleep paths differ sharply across Ohare/Grackle/Core99; environment interrupts feed both battery refresh and `via_pmu_event()`.
