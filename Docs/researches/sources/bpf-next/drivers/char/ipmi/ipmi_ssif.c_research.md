# Research: sources/bpf-next/drivers/char/ipmi/ipmi_ssif.c

Source group: `group-001086-67a273889ad8`
Grouped report: `Docs/researches/groups/group-001086-67a273889ad8_research.md`

## `sources/bpf-next/drivers/char/ipmi/ipmi_ssif.c`
- Purpose: full SSIF host-side IPMI transport over SMBus/I2C, including discovery, probing, async request/response flow, multipart transfers, alerts, stats, sysfs exposure, and platform/DMI integration.
- Important symbols/config: many module params (`addr[]`, `adapter_name[]`, `slave_addrs[]`, `alerts_broken`, `dbg[]`, `dbg_probe`, `tryacpi`, `trydmi`); `struct ssif_info` is the main runtime state, containing message queues, timers, thread state, multipart buffers, capabilities, and stats.
- Core transport flow: `sender()` queues one outstanding `ipmi_smi_msg`; `start_send()`/`start_resend()` encode single vs multipart SMBus writes; `msg_written_handler()` schedules response fetch; `msg_done_handler()` assembles multipart reads, updates driver state (`SSIF_GETTING_FLAGS`, `...EVENTS`, `...MESSAGES`), and delivers messages upward.
- Discovery/probe: supports hardcoded, SMBIOS/DMI, ACPI, and sysfs-created clients via `new_ssif_client()` and the `ssif_infos` list; `ssif_probe()` validates presence with `Get Device ID`, reads interface capabilities, tests multipart semantics (`cmd=8` vs zero-length end), enables event buffer/alerts when possible, starts a kernel thread, creates sysfs stats, then `ipmi_register_smi()`.
- Dependencies/integration: depends on I2C/SMBus, ACPI, DMI, IPMI core (`ipmi_register_smi`, `ipmi_smi_msg_received`, watchdog/event hooks), timers, kthread infrastructure, and platform driver registration for DMI pseudo-devices.
- Risks/study notes: large concurrency surface with spinlocks, timers, alerts, and a worker thread. Only one queued outgoing message (`waiting_msg`) is supported. `shutdown_ssif()` busy-waits on `ssif_state != SSIF_IDLE`. Duplicate-interface resolution prefers ACPI over SMBIOS.
