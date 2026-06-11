# Research: sources/bpf-next/include/linux/mfd/wm8350/wdt.h

Source group: `group-003783-1e546778dc47`
Grouped report: `Docs/researches/groups/group-003783-1e546778dc47_research.md`

## `sources/bpf-next/include/linux/mfd/wm8350/wdt.h`
Purpose: minimal private header for the WM8350 watchdog subdriver.

Important symbols/configuration: watchdog mode/timeout bits `WM8350_WDOG_HIB_MODE`, `WM8350_WDOG_DEBUG`, `WM8350_WDOG_MODE_MASK`, `WM8350_WDOG_TO_MASK`; IRQ index `WM8350_IRQ_SYS_WDOG_TO`; state carrier `struct wm8350_wdt` with only `pdev`.

Dependencies: `platform_device.h`.

Integration role: supplies register bit definitions and the per-device wrapper needed by the watchdog driver implementation.

Risks: this file carries no register address constants or timeout encoding table, so readers need companion implementation to know which register these fields apply to and how `WM8350_WDOG_TO_MASK` maps to real periods.

Study notes: the sparseness suggests the watchdog logic is mostly in the `.c` file; this header mainly standardizes bit masks and the IRQ slot number.
