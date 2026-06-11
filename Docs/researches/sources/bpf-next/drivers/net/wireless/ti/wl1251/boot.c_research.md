# Research: sources/bpf-next/drivers/net/wireless/ti/wl1251/boot.c

Source group: `group-002913-0c8f9895a9ef`
Grouped report: `Docs/researches/groups/group-002913-0c8f9895a9ef_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wl1251/boot.c`
Purpose: firmware/NVS boot path for wl1251, including reset, low-level PLL/init sequencing, firmware upload, NVS upload, and transition into running mode.

Important symbols/configuration: `wl1251_boot_soft_reset()` drives reset polling and disables RX/TX; `wl1251_boot_init_seq()` programs many low-level registers using a `LUT` indexed by reference clock; `wl1251_boot_upload_firmware()` streams firmware chunks into download memory partitions; `wl1251_boot_upload_nvs()` parses an NVS format with burst writes followed by tables; `wl1251_boot_run_firmware()` releases CPU halt, waits for `WL1251_ACX_INTR_INIT_COMPLETE`, fetches mailbox addresses, enables interrupts/events, and reads firmware version; `wl1251_boot()` orchestrates the full sequence.

Dependencies: direct register/memory IO helpers, SPI-related platform behavior, event/ACX helpers, firmware/NVS buffers stored in `struct wl1251`.

Integration role: this is the wl1251 device bring-up pipeline that must succeed before command/event/datapath modules can operate.

Risks: highly hardware-specific magic register programming with little abstraction; timeouts/polls are manual; NVS parsing assumes a specific blob layout; firmware length must be 4-byte aligned; partition switching during upload is error-prone; failure paths can leave partially initialized device state.

Study notes: read `wl1251_boot()` first, then drill into the three main phases: reset/NVS, init-sequence register programming, firmware upload/run. `boot.c` is the most firmware-loader-like file in this subset.
