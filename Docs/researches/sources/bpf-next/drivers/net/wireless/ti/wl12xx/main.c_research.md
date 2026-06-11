# Research: sources/bpf-next/drivers/net/wireless/ti/wl12xx/main.c

Source group: `group-002914-e5ef7440be21`
Grouped report: `Docs/researches/groups/group-002914-e5ef7440be21_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wl12xx/main.c`
- Purpose: wl12xx frontend driver built on wlcore: static configuration defaults, chip identification, clock/PLL/boot setup, interrupt enablement, transport-neutral ops table, firmware-status conversion, MAC/fuse handling, and platform probe/remove.
- Important symbols/config: very large `wl12xx_conf` and `wl12xx_default_priv_conf` seed coexistence, RX/TX, PM, scan, HT, memory, FM-coex, fwlog, rate, and recovery policy. `wl12xx_ops` wires wlcore callbacks for boot, event processing, TX/RX formatting, keying, scan, debugfs, and channel switch. `wl12xx_setup()` resolves refclock/TCXO either from platform data or module params `fref`/`tcxo`.
- Dependencies/integration: heavily depends on wlcore subsystems (`boot`, `io`, `acx`, `tx`, `rx`, debug, scan) and on wl12xx-specific `cmd`, `acx`, `event`, `debugfs`, `conf`, and register definitions. Platform probe allocates via `wlcore_alloc_hw()` and registers through `wlcore_probe()`.
- Risks/study notes: clock/PLL selection paths are chip- and board-sensitive, with several direct top-register accesses and fallback heuristics. `wl12xx_pre_boot()` / `wl12xx_pre_upload()` perform strict sequencing across partitions, DRPW, ELP, and soft reset; this is the main place to study boot ABI. The file also documents the architectural split: wl12xx is mostly a configuration/ops layer over wlcore, unlike wl1251’s self-contained driver.
