# Research: sources/bpf-next/drivers/parport/parport_amiga.c

Source group: `group-002943-7a6f813ed82c`
Grouped report: `Docs/researches/groups/group-002943-7a6f813ed82c_research.md`

## `sources/bpf-next/drivers/parport/parport_amiga.c`
- Purpose: low-level parport backend for the Amiga built-in parallel port.
- Important symbols/config:
  `pp_amiga_ops` wires Amiga register accessors plus generic IEEE 1284 helpers into the parport core.
  `amiga_write_data()` and `amiga_read_data()` access `ciaa.prb`; writes implicitly strobe in hardware.
  `amiga_read_status()` maps CIA status bits into PC-style `PARPORT_STATUS_*`.
  `amiga_data_forward()` / `amiga_data_reverse()` switch the data-direction register.
  `amiga_parallel_probe()` registers the port and IRQ through the platform bus.
- Dependencies:
  Amiga CIA hardware definitions, platform driver framework, parport core, generic IEEE 1284 ops, IRQ handler `parport_irq_handler`.
- Integration role: architecture-specific backend exposing the built-in Amiga port through the generic parport API.
- Risks:
  some control semantics are unimplementable in software and are faked;
  read/write data accesses also trigger `/STROBE`, which may surprise generic callers.
- Study notes:
  the driver is probe-only via `module_platform_driver_probe()`, so the `__refdata` annotation on the driver struct avoids section mismatch warnings;
  hardware capability is narrower than PC-style ports despite using the same higher-level API.
