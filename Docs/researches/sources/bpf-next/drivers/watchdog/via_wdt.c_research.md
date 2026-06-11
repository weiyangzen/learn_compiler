# Research: sources/bpf-next/drivers/watchdog/via_wdt.c

Source group: `group-003517-1eadd5425a7b`
Grouped report: `Docs/researches/groups/group-003517-1eadd5425a7b_research.md`

## `sources/bpf-next/drivers/watchdog/via_wdt.c`
PCI/MMIO watchdog for VIA chipsets that allocates an MMIO window dynamically, enables watchdog/MMIO bits in PCI config space, and then uses an internal kernel timer to keep 1-second hardware periods alive while userspace services a longer logical timeout. Core logic is in `wdt_timer_tick()` and `wdt_reset()`, with `next_heartbeat` representing the userspace deadline and `WDT_HEARTBEAT` driving periodic self-pings; `start()` writes timeout/count and arms the kernel timer. Integration spans PCI config, raw MMIO, a global watchdog device, and a legacy timer model; risks are single-device global state, BIOS/PnP dependency, and split hardware/userspace heartbeat semantics.
