# Research: sources/bpf-next/drivers/parisc/power.c

Source group: `group-002943-7a6f813ed82c`
Grouped report: `Docs/researches/groups/group-002943-7a6f813ed82c_research.md`

## `sources/bpf-next/drivers/parisc/power.c`
- Purpose: PA-RISC soft power-button polling driver with optional QEMU power-off handling and panic-path recovery.
- Important symbols/config:
  `kpowerswd()` is the worker thread; it polls either a firmware-provided MMIO power register or a Gecko CPU diagnostic register bit.
  `process_shutdown()` requires a sustained press for `POWERSWITCH_DOWN_SEC * POWERSWITCH_POLL_PER_SEC` polls, prints to LCD, and sends `SIGINT` to `cad_pid`.
  `power_sysctl_table` exposes `kernel/soft-power`.
  `parisc_panic_event()` re-enables the firmware button path on panic.
  `qemu_power_off()` uses a firmware register write for SeaBIOS/QEMU shutdown.
- Dependencies:
  PDC soft-power APIs, LCD display helper from `asm/led.h`, kthread API, sysctl registration, panic notifier, sys-off handlers.
- Integration role: userspace-visible soft power behavior for PA-RISC machines; it mediates between firmware button status and Linux shutdown semantics.
- Risks:
  polling, not interrupt-driven;
  Gecko diagnostic-bit behavior is documented as potentially sticky after release;
  shutdown logic depends on `kill_cad_pid()` succeeding or falls back to hard power-off.
- Study notes:
  `SYSCTL_FILENAME` is stale commentary; actual proc/sys entry registered is `kernel/soft-power`;
  when disabled, the thread sleeps for `HZ`, otherwise for `HZ/2`;
  QEMU only registers the sys-off handler if firmware reports an MMIO soft-power register.
